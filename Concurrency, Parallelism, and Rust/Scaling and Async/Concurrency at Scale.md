# Concurrency, Parallelism, and Rust: Concurrency at Scale

This note asks how to execute a large dependency graph over a lot of data on **one machine**. It starts with the naive answers (a thread per node, per data item), shows why they break down at scale, derives what we actually need, and arrives at the **thread pool**. It then refines the pool (contention, one queue per thread, **work stealing**, the **injector queue**), steps back to see that a pool is a second scheduler layered on top of the OS one, and ends with when pools work, Rayon, and core pinning.

The Homework 7 implementation of a pool is covered separately in [[Concurrency, Parallelism, and Rust/Homework Projects/Threadpool|Threadpool]]; this note is about *why* pools exist and how they scale.

---

## Thread Pools on One Machine

### How Do We Execute Concurrent Operations

Every concurrent computation has three ingredients:

- **Input data**: the items we want to process (e.g. `data[0]`, `data[1]`, ...).
- **Workers**: the CPUs, or the threads that run on them.
- **Tasks**: the units of computation, produced by [[Concurrency, Parallelism, and Rust/Decomposition/Functional and Hybrid Decomposition|functional]] or [[Concurrency, Parallelism, and Rust/Decomposition/Domain Decomposition|domain decomposition]].

The question is how to map tasks and data onto workers.

### How to Execute This Dependency Graph

![[Concurrency, Parallelism, and Rust/Images/Dependency Graph with Two Threads.png]]

The graph above takes each data item through `Data in`, splits it into four arithmetic chains (`*2`, `/3`, then `+`, `*`, `*`, `-`, and so on), and joins the results with `+` and `mean` before `Data out`. The colouring shows one possible assignment with **two threads**: each node is split in half, the left half working on `data[0]` and the right half on `data[1]`, and the colour of each half says which thread (`T0` or `T1`) runs it. (See [[Concurrency, Parallelism, and Rust/The Concurrent Mindset/Dependency Chains and Dataflow Graphs|Dependency Chains and Dataflow Graphs]] for how these graphs are built.)

We can [[Concurrency, Parallelism, and Rust/Decomposition/Decomposition|decompose]] the work in three ways, and each has a cost:

| Decomposition | Idea | Cost |
|---|---|---|
| **Functional** | Give each thread a node (or chain of nodes); data flows through them like a pipeline | One slow downstream task becomes a **bottleneck**: every item must pass through it, so the whole pipeline runs at its speed |
| **Domain** | Give each thread a slice of the data; each thread runs the whole graph on its items | Often the easiest, but not every problem is **embarrassingly parallel**. In the worst case `data[1]` depends on `data[0]`, so the items must run in order and there is no parallelism |
| **Both** | A thread per node *and* per data item | Needs a **huge number of threads** |

Each choice has a cost, and we want to minimise the worst of those costs (a min-max).

### A Thread per Node, per Data Item

The "both" option, taken literally, spawns one thread for every (node, data item) pair. It fails at both ends of the size range:

- **Small data or small graphs**: it does not pay off. Creating a thread costs more than the node's actual work (a single `*2` or `+45` is a few instructions; spawning a thread means a system call, allocating a stack, and setting up kernel bookkeeping).
- **Huge data**: it does not work at all, because we run out of threads.

How huge is "huge"?

- Each thread's stack is **8 MB** (the usual Linux default), and Linux typically caps the number of threads on the **whole machine**.
- For example, with 1,000,000 data items and the 22-node graph above, one thread per (node, item) is 22 million threads. At 8 MB of stack each that is roughly $22 \times 10^6 \times 8\text{ MB} \approx 176\text{ TB}$ of stack reservation, far past both memory and the thread cap.

### Spawning Threads Only When They Can Run

A refinement is to spawn a node's thread only once its inputs are ready, instead of all at once.

- The **dependency graph becomes implicit**: rather than building the whole graph of threads up front, each finishing task spawns the tasks that now have their inputs. This is more flexible but **slower**, since we still pay the spawn overhead for every node.
- Spawning gradually keeps the number of **live** threads down, but it does **not guarantee** we stay under the thread cap: if the problem is huge, many nodes can become ready at once, and the number of threads is still huge.

### Intermediate Data Blows Up Too

Even with a reasonable number of threads, the **intermediate data** can blow up. Every task that has produced a result its consumer has not yet used holds that result in memory. If producers run ahead of consumers (for example, all the `*2` and `/3` nodes finish across a million items before any of the joins run), all of those partial results are alive at the same time.

---

## What We Need

From these failures we can read off the requirements:

- **A fixed number of threads**, so we never hit the thread cap and pay thread-creation cost only once.
  - But a **dynamic amount of work**, so we can still use all the parallelism there is in the graph.
- **Tasks that run to completion**, so that each task's intermediate data is freed when it ends.
  - A thread's stack and the memory that tracks its state are only freed when the thread ends; a task that finishes quickly gives its memory back quickly, which bounds how much intermediate state is alive.
- **A new abstraction**: spawn a few threads and have them **pull work off a work queue**. This is the pull model from [[Concurrency, Parallelism, and Rust/Decomposition/Dynamic Allocation and Granularity|Dynamic Allocation and Granularity]].

---

## Thread Pools

A **thread pool** is a fixed number of threads that repeatedly take a piece of work off a queue and run it to completion.

- A thread does **not** do one unit of work and exit; it stays alive and goes back for more. That is what makes the thread-creation cost a one-time cost.
- The **caller handles the dependencies**: the pool only runs whatever is in the queue. It is up to the code submitting work to submit a task only once its inputs are ready (for example, by having a finishing task submit its successors).

### The Worker Loop

Each thread's loop is:

1. Take a piece of work.
2. Run it.
3. Repeat.

If the queue is empty, the thread **waits** (blocks) until new work is submitted, rather than spinning.

```mermaid
flowchart LR
    subgraph POOL [Thread pool]
        T0[thread 0]
        T1[thread 1]
    end
    S[Caller] -->|submit closure| Q[pending_queue]
    Q -->|take work| T0
    Q -->|take work| T1
    T0 -->|run to completion, then repeat| Q
    T1 -->|run to completion, then repeat| Q
```

The precise loop (with the condition variable used for waiting) is specified in [[Concurrency, Parallelism, and Rust/Homework Projects/Threadpool#Worker Loop Specification|Threadpool: Worker Loop Specification]].

### Work Is a Closure

- A piece of **work** is a **closure**: a function plus its data (the variables it captured). See [[Concurrency, Parallelism, and Rust/Introduction to Rust/Closures and Trait Objects|Closures and Trait Objects]].
- Submitted closures are placed in a **`pending_queue`** that the threads can grab from.
- A queued closure takes **~32 bytes**; a thread reserves **8 MB** for its stack. That is a ratio of about $8\text{ MB} / 32\text{ B} \approx 250{,}000$, which is why we can afford millions of pending pieces of work but not millions of threads.

---

## How Many Threads

- For **CPU-bound** work, use about **one thread per core** (per hardware thread).
  - What we really want is the number of **physical cores** we have: more threads than cores cannot run at the same time, so the extras only add context switches. See [[Concurrency, Parallelism, and Rust/Threads and Cores/Cores vs Threads|Cores vs Threads]] and [[Concurrency, Parallelism, and Rust/Threads and Cores/SMT and Out-of-Order Execution|SMT and Out-of-Order Execution]] for why hardware threads are not full cores.
- A piece of work is **much smaller** than a thread (32 bytes vs 8 MB), so a few threads can carry a huge amount of work.
- But a piece of work **cannot yield partway**: it runs to completion and holds its thread the whole time. Unlike a thread (preempted by the OS) or a [[Concurrency, Parallelism, and Rust/Coroutines/Coroutines|coroutine]] (which yields), a piece of work has no stack of its own to save, so the pool cannot pause it and run something else on that thread.

---

## Contention

Some things to worry about with a single shared queue:

- **Every thread** in the pool takes work from the **same queue**.
- So every thread **contends** for that one shared queue: the queue is protected by a lock (see [[Concurrency, Parallelism, and Rust/Writing Multithreaded Code/Mutual Exclusion Locks|Mutual Exclusion Locks]]), and every take and every submit must acquire it. The more threads and the smaller the pieces of work, the more time threads spend waiting on that lock instead of working. The lock's cache line also bounces between cores on every acquisition (see [[Concurrency, Parallelism, and Rust/Memory Models/Cache Coherence|Cache Coherence]]).

---

## One Queue per Thread

To reduce contention, give **each thread its own queue**. A thread now mostly touches only its own queue, so threads stop fighting over one lock.

This creates a new problem: work is no longer shared automatically. One thread's queue can run dry while another's is backed up. Two fixes:

- **Work stealing**: a thread whose queue is empty **takes work from another thread's queue**, keeping itself busy.
- **Work donating**: a busy thread **pushes some of its work** to an idle thread's queue.

Stealing is **simpler**: the thread that has nothing to do is the one that does the extra work of rebalancing. With donating, a busy thread has to stop doing useful work to figure out who is idle and hand work over. (The OS uses the same idea for its per-core run queues; see [[Concurrency, Parallelism, and Rust/Threads and Cores/Cache Topology and Scheduler Queues|Cache Topology and Scheduler Queues]].)

```mermaid
flowchart LR
    subgraph W0 [thread 0]
        Q0[Work Queue 0: f0, f2, f4]
    end
    subgraph W1 [thread 1]
        Q1[Work Queue 1: empty]
    end
    Q0 -->|run own work| T0[thread 0 runs]
    Q1 -.->|empty| T1[thread 1 idle]
    T1 ==>|steal| Q0
```

### Injector Queue

![[Concurrency, Parallelism, and Rust/Images/Injector Queue.png]]

With one queue per thread, **new work must somehow decide which queue to go into**.

- Work submitted by a **worker thread** has an obvious home: the submitting thread's own queue. The thread that produced it is already running and its data is likely still in that core's cache.
- Work submitted from **outside the pool** (e.g. the main thread calling `submit`) has no queue of its own. Picking a worker's queue for it is a guess: the caller does not know which worker is idle, and pushing into a worker's queue from outside brings back contention on that queue.

The **injector queue** solves this: it is one extra, shared queue that holds work submitted from outside the pool. In the slide, `f(Data[3])` and `f(Data[4])` sit in the injector queue while thread 0 works through Work Queue 0 (`f(Data[0])`, `f(Data[2])`) and thread 1 works through Work Queue 1 (`f(Data[1])`). Instead of the submitter choosing a queue, the **workers pull** from the injector when they need more work, so the work ends up wherever there is an idle thread. Since workers mostly run from their own queues and only visit the injector for outside work, contention on the shared injector stays low.

A worker looking for its next piece of work therefore has three places to check: its own queue, the injector queue, and other workers' queues (stealing). Rayon is built this way; see [Rayon](#rayon) below and the [Deep Dive](#deep-dive) for the lookup order.

---

## Aren't We Just Reimplementing a Scheduler

![[Concurrency, Parallelism, and Rust/Images/CPUs Threads and Work Layers.png]]

Yes, and that is the point. There are now two scheduling layers:

| Layer | Who schedules | Cost to make and switch |
|---|---|---|
| **CPUs run threads** | The OS scheduler | **Expensive**: creating or switching a thread goes into the kernel, which takes a while |
| **Threads run work** | The thread pool | **Cheap**: a piece of work is a ~32-byte closure in a user-space queue; "switching" is just returning from one closure and calling the next |

The pool keeps the expensive layer small and fixed (a few threads, one per core) and puts all the dynamism in the cheap layer (millions of pieces of work).

**Every problem in systems can be solved with just one more layer of indirection.** The thread pool is that extra layer between threads and work, especially typical of systems programming.

---

## When Do Thread Pools Work

- **CPU-bound tasks**: great. Each piece of work keeps its core busy from start to finish, which is exactly what one-thread-per-core assumes.
- **I/O-bound tasks**: terrible.
  - A thread blocked on I/O **can't run other work**: the piece of work runs to completion, so while it waits on a disk or network read, the thread blocks and nothing else can run on that thread until the I/O completes.
  - With one thread per core, a few blocked pieces of work leave cores idle even though the queue is full.
  - **Event-based programming** fixes this: instead of blocking, work registers interest in an I/O event and gives the thread back, to be resumed when the event fires. (This is the motivation for the async server in Homework 8.)

### Rayon

**Rayon** is Rust's popular thread pool frontend: to parallelise an iterator, change `iter` to `par_iter`.

- Rayon's pool does **work stealing**: **one deque per thread**, plus an **injector queue** for work submitted from outside the pool (exactly the design from [Injector Queue](#injector-queue)).

```rust
// sequential
fn sum_of_squares(input: &[i32]) -> i32 {
    input
        .iter()
        .map(|&i| i * i)
        .sum()
}

// parallel
fn sum_of_squares(input: &[i32]) -> i32 {
    input
        .par_iter() // one-line change
        .map(|&i| i * i)
        .sum()
}
```

- Rust's guarantee of **no data races** is what lets us be confident this one-line change is correct: if the closure touched shared mutable state unsafely, the code would not compile (see [[Concurrency, Parallelism, and Rust/Introduction to Rust/Smart Pointers|Smart Pointers]] for `Send` and `Sync`).
- The cost is that we have to set up and work within the library's model.

---

## Pinning Threads to Cores

Thread pool threads are **not pinned to a core**. If a thread gets **preempted**, the OS may later resume it on a **different core**, where its cache is cold: everything it had loaded into the old core's L1/L2 must be fetched again (see [[Concurrency, Parallelism, and Rust/Threads and Cores/Cache Topology and Scheduler Queues|Cache Topology and Scheduler Queues]] and [[Concurrency, Parallelism, and Rust/Threads and Cores/Preemption and Time Quanta|Preemption and Time Quanta]]).

We can instead **pin** each pool thread to a core, so it always runs on the same core and keeps its cache warm.

The broader lesson: to get performance we need to think **up and down the stack**, from the pool (user space) through the OS scheduler to the hardware (cores and caches).

---

## Deep Dive

- **Where the 8 MB and the thread cap come from**: on Linux the default stack size is the `ulimit -s` value (commonly 8 MB). It is *virtual* address space reserved per thread; physical pages are only allocated as the stack is touched, so the real limit at scale is usually the system-wide cap in `/proc/sys/kernel/threads-max` (plus per-user `ulimit -u` and `pid_max`), and virtual address space on 32-bit systems.
- **How work-stealing deques are used**: each worker treats its own deque as a **stack** (push and pop at the same end, LIFO), while thieves take from the **other end** (FIFO). LIFO for the owner means it runs the most recently created, cache-hot work first, and the owner and thief touch opposite ends, so they rarely conflict. The oldest work at the thief's end also tends to be the largest (e.g. the top half of a recursive split), so one steal moves a big chunk. The standard lock-free design is the **Chase-Lev deque**; Rayon uses the one in `crossbeam-deque`.
- **Rayon's lookup order**: a Rayon worker looking for work roughly does:

  ```text
  loop:
      if let Some(job) = my_deque.pop()          // own work first (LIFO, cache-hot)
          run(job); continue
      if let Some(job) = steal_from_random_peer() // other workers' deques (FIFO end)
          run(job); continue
      if let Some(job) = injector.steal()         // work from outside the pool
          run(job); continue
      sleep until notified
  ```

  Rayon's `join(a, b)` pushes `b` onto the current worker's deque and runs `a` itself; if nobody stole `b` by the time `a` finishes, it pops `b` and runs it locally, so the common case has no cross-thread communication at all.
- **Cross-course**: the same fork-join plus work-stealing model is Java's `ForkJoinPool` from [[Data Structures and Parallelism/Parallelism/Fork-Join|Fork-Join]]. The OS-level layer the pool sits on is covered in [[Operating Systems/Processes/CPU Scheduling|CPU Scheduling]], and queueing behaviour of a pool under load in [[Datacenter Systems/Queuing Theory/Queueing and CPU Scheduling|Queueing and CPU Scheduling]].
- **Pinning in practice**: on Linux, `sched_setaffinity` / `pthread_setaffinity_np` pin a thread to a CPU set; in Rust the `core_affinity` crate wraps this. Pinning trades away the OS's freedom to rebalance, so a pinned thread that gets preempted waits for its core instead of migrating.

---

## Industry Standard Terms

| Course term | Industry equivalent |
|---|---|
| Thread pool | Thread pool / executor (Java `ExecutorService`, .NET `ThreadPool`) |
| Work / closure | Task / job |
| `pending_queue` | Task queue / run queue |
| One queue per thread | Per-worker local queue / deque |
| Work stealing | Work stealing (Cilk, Java `ForkJoinPool`, Go runtime, Tokio) |
| Work donating | Work sharing / work pushing |
| Injector queue | Global queue / external submission queue (Go runtime's global run queue, Tokio's inject queue) |
| CPUs run threads, threads run work | M:N scheduling / user-level scheduling |
| Event-based programming | Asynchronous I/O / event loop (epoll, `async`/`await`) |
| Pinning a thread to a core | CPU affinity |

---

## Related

- [[Concurrency, Parallelism, and Rust/Homework Projects/Threadpool|Threadpool]]: the Homework 7 implementation of a shared-queue pool
- [[Concurrency, Parallelism, and Rust/Decomposition/Decomposition|Decomposition]]: functional, domain, and hybrid decomposition
- [[Concurrency, Parallelism, and Rust/Decomposition/Dynamic Allocation and Granularity|Dynamic Allocation and Granularity]]: the pull model and task granularity
- [[Concurrency, Parallelism, and Rust/Decomposition/Deep Dive|Decomposition Deep Dive]]: work-stealing scheduling
- [[Concurrency, Parallelism, and Rust/Threads and Cores/Cache Topology and Scheduler Queues|Cache Topology and Scheduler Queues]]: OS-level per-core queues, migration, and stealing
- [[Concurrency, Parallelism, and Rust/Coroutines/Coroutines|Coroutines]]: work that can yield partway
- [[Data Structures and Parallelism/Parallelism/Fork-Join|Fork-Join]]
- [[Operating Systems/Processes/CPU Scheduling|CPU Scheduling]]
