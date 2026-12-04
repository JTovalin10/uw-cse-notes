# Concurrency, Parallelism, and Rust: Study Guide

This guide is built from the notes in this course. Part 1 lists the topics to know, each linked to the note that covers it. Part 2 is a set of practice questions on those topics. Answers are in collapsed callouts: try the question first, then click to expand. Questions are tagged **[Concept]**, **[Trace]** (work through a schedule or execution), **[Code]** (read or write code), or **[Compile?]** (decide whether Rust accepts it).

---

# Part 1: Topics to Know

## 1. Why Concurrency and Parallelism
- Concurrency (program structure) vs parallelism (simultaneous physical execution): [[Concurrency, Parallelism, and Rust/Decomposition/Concurrency vs Parallelism and the Decomposition Mandate|Concurrency vs Parallelism]]
- Power wall, end of frequency scaling, why software must be parallel: [[Concurrency, Parallelism, and Rust/The Concurrent Mindset/Course Overview and Hardware Drivers|Course Overview and Hardware Drivers]]
- Scale-up (data parallelism) vs specialization (task parallelism), NASCAR vs F1 pit stop: [[Concurrency, Parallelism, and Rust/The Concurrent Mindset/Assembly Line and Scaling Strategies|Assembly Line and Scaling Strategies]]
- Dependency graphs, concurrent events, bubbling: [[Concurrency, Parallelism, and Rust/The Concurrent Mindset/Dependency Chains and Dataflow Graphs|Dependency Chains and Dataflow Graphs]]

## 2. Decomposition and Scaling
- Domain decomposition, block vs cyclic, neighbor overlap: [[Concurrency, Parallelism, and Rust/Decomposition/Domain Decomposition|Domain Decomposition]]
- Dynamic pull model, stragglers, granularity $G$: [[Concurrency, Parallelism, and Rust/Decomposition/Dynamic Allocation and Granularity|Dynamic Allocation and Granularity]]
- Functional decomposition, latency vs throughput, hybrid: [[Concurrency, Parallelism, and Rust/Decomposition/Functional and Hybrid Decomposition|Functional and Hybrid Decomposition]]
- Amdahl, Gustafson, baseline invariant: [[Concurrency, Parallelism, and Rust/Decomposition/Scaling Laws|Scaling Laws]]

## 3. Threads, Cores, and Hardware
- Thread abstraction, shared vs private memory, `thread_create/yield/join/exit`: [[Concurrency, Parallelism, and Rust/Threads and Cores/Thread Memory Layout and Abstraction|Thread Memory Layout and Abstraction]]
- Threads vs coroutines, nondeterministic speeds: [[Concurrency, Parallelism, and Rust/Threads and Cores/Cores vs Threads|Cores vs Threads]]
- Preemption, time quanta, timer interrupts: [[Concurrency, Parallelism, and Rust/Threads and Cores/Preemption and Time Quanta|Preemption and Time Quanta]]
- Thread migration, core-local queues, work stealing: [[Concurrency, Parallelism, and Rust/Threads and Cores/Cache Topology and Scheduler Queues|Cache Topology and Scheduler Queues]]
- False sharing and padding: [[Concurrency, Parallelism, and Rust/Threads and Cores/False Sharing|False Sharing]]
- SMT, out-of-order execution: [[Concurrency, Parallelism, and Rust/Threads and Cores/SMT and Out-of-Order Execution|SMT and Out-of-Order Execution]]
- Interleaving invariant: [[Concurrency, Parallelism, and Rust/Threads and Cores/Non-Deterministic Interleaving Invariant|Non-Deterministic Interleaving Invariant]]

## 4. Writing Multithreaded Code
- Three conditions of a data race, interleaving count, three elimination strategies: [[Concurrency, Parallelism, and Rust/Writing Multithreaded Code/Data Races and Interleavings|Data Races and Interleavings]]
- Barriers (coarse-grained): [[Concurrency, Parallelism, and Rust/Writing Multithreaded Code/Barriers|Barriers]]
- Mutexes (fine-grained), costs, alternatives: [[Concurrency, Parallelism, and Rust/Writing Multithreaded Code/Mutual Exclusion Locks|Mutual Exclusion Locks]]
- Compiler and hardware reordering, `volatile`, fences: [[Concurrency, Parallelism, and Rust/Writing Multithreaded Code/Memory Reordering and Fences|Memory Reordering and Fences]]

## 5. Cache Coherence and Memory Consistency
- Write-back, write-allocate, valid/dirty/tag, MSI, MESI, MOESI, MESIF, snooping vs directory: [[Concurrency, Parallelism, and Rust/Memory Models/Cache Coherence|Cache Coherence]]
- Coherence vs consistency, SC, store buffers, x86-TSO, PSO, ARM, fences, message passing, `Ordering`: [[Concurrency, Parallelism, and Rust/Memory Models/Memory Consistency|Memory Consistency]]

## 6. Deadlock and Model Checking
- Wait-for graph, four conditions, lock ordering, `try_lock` and livelock, Banker's Algorithm: [[Concurrency, Parallelism, and Rust/Correctness and Verification/Deadlocks|Deadlocks]]
- Safety vs liveness, state-space reductions, Loom, Shuttle, LTL: [[Concurrency, Parallelism, and Rust/Correctness and Verification/Model Checking|Model Checking]]

## 7. Coroutines, Stacks, and Channels
- Why coroutines, cooperative vs preemptive, design space (stackful, lazy vs eager spawn): [[Concurrency, Parallelism, and Rust/Coroutines/Limits of OS Threads and the Coroutine Abstraction|Limits of OS Threads and the Coroutine Abstraction]]
- `struct Routine`, `ready_q`, `current_routine`, offset 0 invariant: [[Concurrency, Parallelism, and Rust/Coroutines/Coroutine Memory Layout and Control Block|Coroutine Memory Layout and Control Block]]
- `routine_switch.S`, callee-saved registers: [[Concurrency, Parallelism, and Rust/Coroutines/Assembly Context Switch|Assembly Context Switch]]
- Rendezvous channels, causal ordering: [[Concurrency, Parallelism, and Rust/Coroutines/Channels and Rendezvous Semantics|Channels and Rendezvous Semantics]]
- `send`, `receive`, `yieldOnto`: [[Concurrency, Parallelism, and Rust/Coroutines/Channel Queue Mechanics|Channel Queue Mechanics]]
- Latching return values: [[Concurrency, Parallelism, and Rust/Coroutines/Latching Return Values and Generators|Latching Return Values and Generators]]
- Buffered vs unbuffered, pointer ownership, barrier channel pattern: [[Concurrency, Parallelism, and Rust/Coroutines/Channel Flavors and Synchronization Patterns|Channel Flavors and Synchronization Patterns]]

## 8. Implementing Threads and Synchronization Primitives
- LAPIC, interrupts, `cli`/`sti`, atomic RMW, spinlocks, ISL: [[Concurrency, Parallelism, and Rust/Implementing Threads/Implementing Threads|Implementing Threads]]
- Semaphore, mutex, barrier, CondVar relationships, `InterruptSafeLock`: [[Concurrency, Parallelism, and Rust/Implementing Threads/Synchronization Primitives|Synchronization Primitives]]
- Thread-safe channel (three attempts), atomic block-and-unlock, mutex `while` vs `if`, semaphores, bounded buffer, RwLock, monitors, priority inversion: [[Concurrency, Parallelism, and Rust/Implementing Threads/Implementing Synchronization Primitives|Implementing Synchronization Primitives]]

## 9. Rust Language
- Why Rust, categories of code, `&` vs `&mut`, ownership, moves, `Copy`, borrowing: [[Concurrency, Parallelism, and Rust/Introduction to Rust/Introduction to Rust|Introduction to Rust]]
- `Result`, `?`, `Option`, slices, `String` vs `&str`: [[Concurrency, Parallelism, and Rust/Introduction to Rust/String, Slices, and Borrowing|String, Slices, and Borrowing]]
- Lifetimes, `'a`, `'static`: [[Concurrency, Parallelism, and Rust/Introduction to Rust/Borrow Checker|Borrow Checker]]
- Traits, bounds, `Drop`, marker traits, `Iterator`: [[Concurrency, Parallelism, and Rust/Introduction to Rust/Traits|Traits]]
- Closure capture, `move`, `Fn`/`FnMut`/`FnOnce`, static vs dynamic dispatch, vtables: [[Concurrency, Parallelism, and Rust/Introduction to Rust/Closures and Trait Objects|Closures and Trait Objects]]
- `Box`, `Rc`, `Arc`, `Send`, `Sync`, `Arc<Mutex<T>>`: [[Concurrency, Parallelism, and Rust/Introduction to Rust/Smart Pointers|Smart Pointers]]
- `RefCell`, interior mutability, `thread::spawn`, `thread::scope`, poisoning, atomics, `Condvar`: [[Concurrency, Parallelism, and Rust/Introduction to Rust/Threads and Shared State in Rust|Threads and Shared State in Rust]]

## 10. Homework Topics
- ThreadPool (Homework 7): [[Concurrency, Parallelism, and Rust/Homework Projects/Threadpool|Threadpool]]
- Cuckoo hashmap: [[Concurrency, Parallelism, and Rust/Homework Projects/Cuckoo Hashmap|Cuckoo Hashmap]]

---

# Part 2: Practice Questions

## 1. Concurrency vs Parallelism

**Q1.1 [Concept]** Define concurrency and parallelism. Can a program be concurrent on a single-core machine? Can it be parallel without being concurrent?

> [!success]- Answer
> Concurrency is a structural property of the program: its dependency graph has tasks with no causal path between them, so they could run at the same time. Parallelism is a physical property of an execution: multiple processing units actually compute at the same instant. A concurrent program on one core is fine: the OS or runtime interleaves the tasks. Parallelism needs concurrency: if the graph is strictly sequential ($A \rightarrow B \rightarrow C$), no number of cores helps. Exposing concurrency is the prerequisite for parallel speedup.

**Q1.2 [Concept]** State the formal condition under which two events $x$ and $y$ are concurrent in a dependency graph. In the F1 pit stop, are "loosen nut on front-left wheel" and "loosen nut on rear-right wheel" concurrent? Is "remove old tire" concurrent with "loosen nut" on the same wheel?

> [!success]- Answer
> $\text{Concurrent}(x, y) \iff \neg(x \rightarrow^* y) \land \neg(y \rightarrow^* x)$: neither has a directed path to the other. The two different wheels are concurrent: each wheel runs its own chain independently once the car is jacked up. On the same wheel, loosen nut $\rightarrow$ remove old tire is a dependency chain, so they are not concurrent.

**Q1.3 [Concept]** Why did chip makers move to multicore? What does that imply for software written for a single core?

> [!success]- Answer
> The power wall: clock frequency cannot rise much without dissipating unsustainable heat, so single-core speed plateaued (the end of Dennard-style free speedups). Manufacturers packed more cores on a die instead. Software no longer gets faster on newer hardware automatically; it must be structured to run concurrently and in parallel.

**Q1.4 [Concept]** Contrast scale-up and specialization as ways to organize $N$ workers. Which one does a Formula 1 pit crew use and why is it faster than a NASCAR crew?

> [!success]- Answer
> Scale-up (data parallelism): workers do the same task on different chunks, which raises coordination overhead as they contend for shared resources. Specialization (task parallelism): each worker does one dedicated step in a pipeline, so each needs to know only its own interface. An F1 crew (about 20 people, around 2 seconds) is highly specialized, with one atomic action per person in place (jacks, and 3 people per wheel). A NASCAR crew (6 to 7 people, around 10 seconds) has people covering multiple responsibilities and moving around the car.

**Q1.5 [Concept]** What is bubbling? Give a case where it happens in the pit stop dataflow graph.

> [!success]- Answer
> Bubbling is idle time (pipeline stall) when tasks block waiting on the slowest upstream task on the critical path. In the pit stop, the car can only be lowered after all four wheel chains finish (a barrier). If three wheels finish in 1.8 s and one takes 3.0 s, the other three crews idle for 1.2 s.

---

## 2. Decomposition and Scaling Laws

**Q2.1 [Concept]** Compare domain decomposition and functional decomposition. For each, what do workers share (code or data), and what does each scale with?

> [!success]- Answer
> Domain decomposition partitions the data: every worker runs the same code on its own chunk, and it scales with dataset size and worker count. Functional decomposition partitions the algorithm steps: each worker runs a different stage, connected by channels or queues, so it scales with the number of stages and is limited by the slowest stage.

**Q2.2 [Concept]** What is an embarrassingly parallel workload? What changes when workers need neighbor data, as in a 2D image blur?

> [!success]- Answer
> Every worker finishes its chunk with zero communication or synchronization (element-wise vector add, independent rays), so speedup is near linear. In a stencil like a blur, a pixel on the edge of a partition needs pixels in the neighbor's partition (the neighbor overlap, also called halo or ghost cells). Workers must read or exchange boundary data, which brings communication, barriers, and cache contention.

**Q2.3 [Concept]** Compare block and cyclic distribution on cache locality and on load balance for skewed work.

> [!success]- Answer
> Block gives each worker contiguous data: best spatial locality, since workers stream through contiguous cache lines. But if some regions cost more (a complex foreground vs blank sky), light-block workers finish early and idle. Cyclic (round-robin) spreads heavy regions across all workers, so it balances skewed work, but strided access hurts cache-line use and risks false sharing if strides land inside one 64-byte line.

**Q2.4 [Concept]** Explain the straggler effect and the dynamic pull model. What does the pull model cost?

> [!success]- Answer
> The slowest worker sets total runtime: if three finish in 2 s and one in 10 s, three cores idle for 8 s. In the pull model the data is split into many tasks in a shared work queue and each worker pulls the next task when free, so the load balances itself. The cost is coordination: time spent synchronizing on the queue (atomics, locks, cache invalidations on queue metadata) is time not spent working.

**Q2.5 [Concept]** Define granularity $G$. What goes wrong when $G$ is very large? Very small?

> [!success]- Answer
> $G = T_{\text{computation}} / T_{\text{communication}}$. Large $G$ (coarse-grained, few big tasks): little overhead, but poor load balancing, since a heavy task or jitter leaves other workers with nothing to pick up. Small $G$ (fine-grained, many tiny tasks): great balancing, but synchronization overhead can rival the actual work and kill the speedup. A subproblem is worth delegating only if computing it takes much longer than packaging and transferring it.

**Q2.6 [Trace]** A 4-stage pipeline has stage times 2 ms, 5 ms, 3 ms, 4 ms. (a) What is the maximum steady-state throughput? (b) Does pipelining reduce the time for one element to get through? (c) Which stages see bubbles?

> [!success]- Answer
> (a) $1/\max(T_i) = 1/5$ ms, so 200 elements per second. (b) No. Latency of one element is at least $2+5+3+4 = 14$ ms (slightly more with inter-thread synchronization). Pipelining raises throughput, not latency. (c) The 5 ms stage is the bottleneck. Upstream of it, the 2 ms stage is backpressured (blocked waiting for its output buffer to drain); downstream, the 3 ms and 4 ms stages are starved and idle waiting for input.

**Q2.7 [Concept]** Give an example of hybrid decomposition and the tradeoff it brings.

> [!success]- Answer
> An outer functional pipeline (video ingestion, frame decoding, computer-vision analysis, output encoding) where the compute-heavy analysis stage uses domain decomposition, spreading frames or pixel blocks over a thread pool. It maximizes concurrency and hardware use, but adds layered communication, buffer management, and multi-tier synchronization overhead.

**Q2.8 [Code]** State Amdahl's law. A program is 20% serial. What is the speedup on 4 workers, and what is the best possible speedup on any number of workers?

> [!success]- Answer
> $S_N = \dfrac{1}{f + \frac{1-f}{N}}$. With $f = 0.2$, $N = 4$: $S = 1/(0.2 + 0.8/4) = 1/0.4 = 2.5$. As $N \to \infty$, $S \to 1/f = 5$. The serial fraction caps speedup for a fixed problem size.

**Q2.9 [Code]** State Gustafson's law and use it for $f = 0.1$, $N = 16$. How does its assumption differ from Amdahl's?

> [!success]- Answer
> $S_{\text{scaled}}(N) = f + (1-f)N = N - f(N-1)$, so $16 - 0.1 \cdot 15 = 14.5$. Amdahl fixes the problem size (strong scaling). Gustafson lets the problem grow with the number of processors (weak scaling): the parallel part grows with data size while serial setup stays roughly fixed, so speedup stays near linear.

**Q2.10 [Concept]** When reporting parallel speedup, what must $T_1$ be, and why not just run the parallel code with one thread?

> [!success]- Answer
> $S = T_{\text{best serial}} / T_{\text{parallel}}$, using the fastest known serial algorithm. A parallel algorithm run with one thread still carries coordination data structures and synchronization overhead, which inflates $T_1$ and makes speedup look better than it really is.

---

## 3. Threads, Cores, and Hardware

**Q3.1 [Concept]** What does a thread share with other threads in its process, and what is private? Why does each thread need its own stack and registers?

> [!success]- Answer
> Shared: global/static data, text segment, and the heap. Private: registers (PC/RIP, RSP, general-purpose) and the execution stack. Each thread is an independent flow of control, so it needs its own program counter, its own stack pointer, and its own stack for local variables and return addresses.

**Q3.2 [Concept]** What are the rules of the thread abstraction, and what does "correct" mean under it?

> [!success]- Answer
> (1) Assume an unlimited number of virtual cores, one per thread. (2) Threads run at variable, unpredictable speeds and may pause at any boundary. (3) Correct software must produce valid results under every possible scheduling interleaving. Formally, the final state must be valid for every schedule that preserves each thread's program order.

**Q3.3 [Concept]** What is the difference between a coroutine and a thread in how control is transferred?

> [!success]- Answer
> A coroutine switches only at explicit yield points (`yield()`, blocking on a channel), so control flow is deterministic. A thread is like a coroutine that the OS forcibly interrupts with a timer at arbitrary instructions, which allows multiplexing over cores but introduces nondeterministic interleavings.

**Q3.4 [Trace]** Walk through what happens when a thread's time quantum expires.

> [!success]- Answer
> A hardware timer interrupt fires. The CPU traps from Ring 3 to Ring 0 into the kernel. The kernel saves the running thread's state (RIP, RSP, registers) in its TCB, picks the next thread from the ready queue, restores that thread's registers from its TCB, and returns from the interrupt back to user mode in the new thread.

**Q3.5 [Concept]** Trade-off of short vs long time quanta?

> [!success]- Answer
> Short: low scheduling latency and good responsiveness, but more context-switch overhead and cache thrashing. Long: higher throughput, minimal time in the kernel, but interactive threads see delays.

**Q3.6 [Concept]** Why does moving a thread from core 0 to core 1 cost performance even though coherence keeps memory correct? Compare core-local queues with work stealing.

> [!success]- Answer
> The thread's hot data sits in core 0's private L1/L2. On core 1 it takes misses and must fetch data from L3 or DRAM (or via coherence transfers across the interconnect). Core-local queues keep threads on the core with warm caches (high hit rate) but can leave a core idle while another is backlogged. Work stealing lets idle cores take threads from backlogged queues, eliminating idling at the price of locality.

**Q3.7 [Trace]** Two threads on different cores increment two different counters that happen to share one 64-byte cache line. There is no data race. Why is it slow?

> [!success]- Answer
> This is false sharing. Core 0's write invalidates the whole line in core 1's cache (MESI marks it Invalid). Core 1's write then misses and must pull the line back, invalidating core 0's copy, and so on: the line bounces between cores. Fix: pad or align each variable to its own cache line (`#[repr(align(64))]` in Rust, `alignas(std::hardware_destructive_interference_size)` in C++).

**Q3.8 [Concept]** Why does cache line padding not help with SMT contention?

> [!success]- Answer
> Hardware threads on one physical core share the same L1 cache, so lines never move between separate caches. Padding only fixes inter-cache invalidation. SMT contention is for shared execution units (ALUs, FPUs), which padding does not change. Two compute-heavy hardware threads can be slower than two real cores.

**Q3.9 [Concept]** What does SMT duplicate and what does it share? When does it help?

> [!success]- Answer
> It duplicates the architectural register set (PC, RSP, GPRs) and shares execution pipelines (ALUs, FPUs, vector units) and L1/L2 caches. It helps when one hardware thread stalls (such as on a cache miss) so the other can use idle execution units. An 8-core CPU with 2-way SMT shows 16 logical cores.

---

## 4. Writing Multithreaded Code

**Q4.1 [Concept]** List the three conditions that together make a data race. Give the "readers XOR writer" rule.

> [!success]- Answer
> (1) Two or more threads access the same memory address, (2) at least one access is a write, (3) no synchronization (lock, barrier, channel, happens-before edge) orders them. Safe concurrent access means either all accesses are reads, or exactly one thread accesses the data: many readers or one writer, never both.

**Q4.2 [Trace]** Two threads each do `counter += 1` (read, increment, write) starting at 0. Show an interleaving that leaves the counter at 1.

> [!success]- Answer
> T1 reads 0 into a register. Timer preemption. T2 reads 0, increments to 1, writes 1. T1 resumes, increments its register (0) to 1, and writes 1, overwriting T2's update. Expected 2, got 1: a lost update. Preemption can land between any two assembly instructions, not between source statements.

**Q4.3 [Code]** How many interleavings do two threads of 20 instructions each have? Why does this make testing weak evidence of correctness?

> [!success]- Answer
> $\binom{40}{20} \approx 1.4 \times 10^{11}$. In general $\frac{(X N)!}{(N!)^X}$ for $X$ threads of $N$ instructions, which grows like $4^N/\sqrt{\pi N}$ for two threads. Almost all schedules run correctly in tests, and a tiny fraction of edge-case preemptions corrupt state under production load (Heisenbugs), so running a test a few hundred times proves little.

**Q4.4 [Concept]** Name three strategies to eliminate data races.

> [!success]- Answer
> (1) Disjoint memory partitioning (threads work on non-overlapping regions, then reduce or gather). (2) Immutable shared data (read-only after initialization). (3) Mutual exclusion and synchronization (locks, barriers, channels) enforcing happens-before.

**Q4.5 [Concept]** Contrast a barrier and a mutex: what interleavings does each forbid?

> [!success]- Answer
> A barrier is coarse-grained: all $N$ threads must finish phase $K$ before any starts phase $K+1$, so cross-phase interleavings are prohibited (at the cost of bubbling when threads wait for stragglers). A mutex is fine-grained: it restricts interleaving only inside the critical section, so outside it threads run freely, which gives more throughput but permits far more global interleavings.

**Q4.6 [Trace]** Three threads reach a barrier initialized with $N = 3$ at different times. Describe what each `wait(b)` does.

> [!success]- Answer
> Each call atomically increments an arrival counter. The first two see a count below 3 and block (sleep, yielding the core). The third arrival meets the threshold, resets the counter, and wakes all waiting threads; all three then proceed into phase 2. All phase-1 writes are guaranteed complete and visible before any phase-2 reads.

**Q4.7 [Concept]** List three dangers or costs of mutexes and three alternatives.

> [!success]- Answer
> Dangers: deadlock (circular wait, double-locking a non-reentrant lock, early return skipping `unlock`), overhead (uncontended lock/unlock uses atomic RMW such as `LOCK CMPXCHG`, tens to 100 ns; contention means kernel sleeps and wakeups like `futex`, microseconds), and hard-to-reproduce timing bugs. Alternatives: channels / message passing (CSP), lock-free and wait-free structures (CAS, fetch-and-add), share-nothing partitioning, `RwLock`, and spinlocks for very short sections.

**Q4.8 [Trace]** Thread 1 writes a buffer then sets `flag = 1`; thread 2 spins on `flag` then reads the buffer. Name two separate reasons thread 2 may read garbage.

> [!success]- Answer
> (1) The compiler may reorder the store to `flag` before the buffer writes (as-if rule, assuming single-threaded semantics), or hoist the `flag` load out of the loop. (2) The CPU may reorder at the hardware level through store buffers and out-of-order execution (on weak architectures such as ARM, stores can become visible out of order). Fix with proper synchronization (atomics with Release/Acquire, locks) or fences.

**Q4.9 [Concept]** Does `volatile` in C make a variable safe to share between threads? What does it do?

> [!success]- Answer
> No. It only tells the compiler the value can change outside program flow, so it must not cache it in a register or drop reads and writes. It generates no hardware fences and does not make operations atomic, so it does not stop CPU reordering or lost updates.

---

## 5. Cache Coherence

**Q5.1 [Trace]** Both caches hold `x = 0` (memory also 0). Core 0 writes `x = 5` and core 1 reads `x`. What does core 1 get without coherence, and why does a lock not fix it?

> [!success]- Answer
> The write-back cache only updates core 0's local copy (dirty); memory still has 0. Core 1 hits on its own stale copy and reads 0. A lock would not help because the lock variable itself is cached the same way, so the lock state is also stale.

**Q5.2 [Concept]** What are the two things coherence guarantees per location? What does it not guarantee?

> [!success]- Answer
> Write propagation (every write is eventually seen by every core's later reads) and write serialization (all cores see writes to that location in the same order). It says nothing about the order in which a core sees writes to two different locations (that is memory consistency), and it does not make a read-modify-write atomic.

**Q5.3 [Concept]** Define MSI states and the "one writer or many readers" rule.

> [!success]- Answer
> M (Modified): no other cache has a valid copy, may differ from memory, reads and writes allowed. S (Shared): one of possibly many copies, matches memory, read only. I (Invalid): no valid copy. At any time a line is in M in one cache, or S in several, never both.

**Q5.4 [Trace]** Under MESI, core 0 reads `x` (no other cache has it), writes it, and then core 1 reads it. Give the state of the line in each cache after each step.

> [!success]- Answer
> Core 0 read miss, nobody else has it: core 0 = E (core 1 = I). Core 0 write: E becomes M silently with no bus request. Core 1 read: core 0 (in M) snoops the `BusRd`, flushes the data (memory updated) and downgrades to S; core 1 loads it as S. Final: both S, memory up to date.

**Q5.5 [Concept]** What does MESI's Exclusive state buy over MSI?

> [!success]- Answer
> The common `x += 1` on private data does a read then a write. In MSI that costs two bus requests (`BusRd`, then `BusUpgr`). In MESI the read miss with no sharers lands in E, and the write moves E to M with no bus traffic, so less memory-bus traffic.

**Q5.6 [Concept]** What do O (MOESI) and F (MESIF) add?

> [!success]- Answer
> Owned: the owner keeps a modified line while others share it and writes it back later, so there is no write-back on every read by another core. Forward: of the shared copies, one is designated to answer requests so several caches do not respond at once.

**Q5.7 [Concept]** Compare snooping and directory coherence.

> [!success]- Answer
> Snooping: every cache sees every request on a bus. It is simpler and has fewer hops (lower latency), but the bus is the bottleneck as cores grow. Directory: stores per block which caches hold it and in what state, and messages only those caches. It needs extra storage and extra hops, but scales to many cores. Real chips mix them (snooping within a core group plus snoop filters, a small directory).

**Q5.8 [Concept]** What are `valid`, `dirty`, and `tag` in a cache line, and what are write-back and write-allocate?

> [!success]- Answer
> valid: the data is usable; dirty: the line was written; tag: which memory block the line holds. Write-back: a write only changes the cached line (dirty), memory is updated when the dirty block is evicted. Write-allocate: a write to a block not in cache first reads the block in.

---

## 6. Memory Consistency

**Q6.1 [Concept]** Define sequential consistency. Why can you ignore caches when reasoning under it?

> [!success]- Answer
> The result is as if all accesses ran one at a time in some single order, with each thread's accesses appearing in its own program order (Lamport 1979). Since caches are coherent, no core sees a stale copy, so we can model memory as a single resource serving one access at a time.

**Q6.2 [Trace]** Initially `x = y = 0`. T0: `x = 1; r0 = y`. T1: `y = 1; r1 = x`. Which `(r0, r1)` outcomes are possible under SC? Under x86-TSO? Explain the `0 0` case.

> [!success]- Answer
> SC: `0 1`, `1 0`, `1 1`. x86-TSO: all four including `0 0`. `0 0` needs both loads before both stores, but each load follows its own thread's store in program order, which forms a cycle, so no interleaving yields it. On x86 each store waits in its core's store buffer while the later load runs and reads memory, which does not yet have the other thread's store. Only the owning core sees the buffered store.

**Q6.3 [Concept]** Why do CPUs have store buffers, and what does a load check first?

> [!success]- Answer
> A store that misses the cache may wait hundreds of cycles for the line; under SC every later load would wait too. A store buffer queues the store so later loads go ahead. A load checks its own core's store buffer first (so a thread sees its own writes), but other cores cannot see buffered stores.

**Q6.4 [Concept]** Fill in the table: which program-order pairs (to different locations) does each model keep ordered?

| | SC | x86 TSO | PSO | ARM |
|---|---|---|---|---|
| store then load | ? | ? | ? | ? |
| store then store | ? | ? | ? | ? |
| load then load | ? | ? | ? | ? |
| load then store | ? | ? | ? | ? |

> [!success]- Answer
> | | SC | x86 TSO | PSO | ARM |
> |---|---|---|---|---|
> | store then load | kept | not kept | not kept | not kept |
> | store then store | kept | kept | not kept | not kept |
> | load then load | kept | kept | kept | not kept |
> | load then store | kept | kept | kept | not kept |
>
> Each model relaxes one more row going SC to TSO to PSO to ARM. x86's only relaxation is exactly what a store buffer does.

**Q6.5 [Trace]** Message passing: P0: `data = 1; flag = 1`. P1: `r0 = flag; r1 = data`. Is `r0 = 1, r1 = 0` possible on SC, x86-TSO, PSO? How do you prevent it on PSO?

> [!success]- Answer
> SC: no. x86-TSO: no (stores are not reordered with stores, and loads not with loads), so message passing works on x86 with no fence. PSO: yes, since stores to different locations can reach memory out of order, so `flag = 1` can become visible before `data = 1`. Put an `mfence` between `data = 1` and `flag = 1` so `data` drains first.

**Q6.6 [Code]** Add one fence to the store-buffering program so `0 0` becomes impossible on x86. Where does it go and what does it do?

> [!success]- Answer
> Put `mfence` in each thread between the store and the load (`x = 1; mfence; r0 = y`, and `y = 1; mfence; r1 = x`). It forces the core to drain its store buffer before any later load runs, so at least one load sees the other thread's store. Outcomes become `0 1`, `1 0`, `1 1`, as under SC.

**Q6.7 [Concept]** Explain Rust's atomic orderings and what each guarantees. Which one fixes store buffering?

> [!success]- Answer
> `SeqCst`: all `SeqCst` operations appear in one agreed total order, so no reordering (this rules out `0 0`). `Release` (stores): earlier reads and writes will not move past it. `Acquire` (loads): later accesses stay after it. They work only when the acquire reads the value the release wrote, and they pair like `unlock`/`lock`. `Relaxed`: atomic but no ordering with other locations. `AcqRel`: both halves for read-modify-writes. Only `SeqCst` fixes store buffering; Release/Acquire do not.

**Q6.8 [Concept]** Which ordering would you pick for (a) a counter read after all workers join, (b) handing a buffer from producer to consumer via a flag, (c) a general default?

> [!success]- Answer
> (a) `Relaxed`: no other data depends on the value, and coherence suffices for one location. (b) `Release` on the store of the flag and `Acquire` on the load. (c) `SeqCst`: start there and weaken only with a reason; better still, use a lock, channel, or `OnceLock` when one fits.

**Q6.9 [Concept]** What does the language memory model promise about programs with no data races, and what is a data race here?

> [!success]- Answer
> A data race is undefined behavior: two threads access one location, at least one writes, at least one access is not atomic, and nothing orders them. A program with no data races whose atomics all use `SeqCst` behaves as if sequentially consistent. Safe Rust does not compile a data race.

**Q6.10 [Concept]** `while !done {}` on a plain `bool` loops forever even after another thread sets `done`. Why?

> [!success]- Answer
> The compiler assumes single-threaded semantics: nothing in the loop changes `done`, so it may read it once and loop forever. Each language has a memory model saying what the compiler and hardware may do; use an atomic (or a lock) so the access is not optimized away or reordered.

---

## 7. Deadlock

**Q7.1 [Concept]** What is a deadlock, and what is the wait-for graph?

> [!success]- Answer
> A deadlock is an over-constrained execution: a cycle of threads each waiting for a resource that the next holds, so nothing can progress (like $A \rightarrow B \land B \rightarrow A$). In the wait-for graph, an edge goes from each waiting thread to the thread holding what it wants. A cycle is a deadlock.

**Q7.2 [Concept]** List the four conditions for deadlock. How does ordering the locks break one of them, and why does it work?

> [!success]- Answer
> (1) Limited resources (mutual exclusion), (2) no preemption, (3) hold and wait, (4) circular wait. All four must hold. Number every lock and always acquire in increasing order: this breaks circular wait. A thread waiting for lock $k$ holds only locks below $k$, so in a cycle some thread would have to hold a higher lock while waiting for a lower one, which the ordering forbids.

**Q7.3 [Code]** Five dining philosophers each grab the left chopstick, then the right. What happens? Give the lock-ordering fix.

> [!success]- Answer
> If all grab left first, each holds one and waits forever for the other: a cycle (P0 waits for P1, ..., P4 waits for P0). Fix: take the lower-numbered chopstick first: `let (first, second) = (left.min(right), left.max(right));` then lock `first` then `second`. The last philosopher, whose left is the highest index, no longer closes the cycle.

**Q7.4 [Concept]** Release-and-retry with `try_lock` avoids deadlock. What new problem does it introduce?

> [!success]- Answer
> Livelock: everyone takes a lock, fails the `try_lock` on the second, puts the first back, and retries, forever with no progress. It breaks hold and wait, but no thread ever completes.

**Q7.5 [Trace]** Banker's Algorithm: available cash 3; three customers with limits `[10, 4, 9]` and current loans `[5, 2, 2]`. Is the state safe? What if cash were 1?

> [!success]- Answer
> Remaining needs are `[5, 2, 7]`. With cash 3: customer 1 needs 2 and 2 <= 3, finishes and repays, so cash = 5. Customer 0 needs 5 <= 5, finishes, cash = 10. Customer 2 needs 7 <= 10, finishes. A full ordering exists, so it is safe. With cash 1, nobody's need (5, 2, 7) fits, so no one can finish: unsafe, and the request should have been denied.

**Q7.6 [Concept]** What are the requirements and costs of the Banker's Algorithm?

> [!success]- Answer
> Each thread must declare its maximum in advance (often hard to know), it fits resources counted in units (memory, money, disk) rather than locks, and it allows overcommitting (maximums can exceed the supply). The safety check costs $O(n^2)$ per request for $n$ threads and one resource, and $O(m \cdot n^2)$ for $m$ resource kinds.

**Q7.7 [Concept]** Name the three high-level responses to deadlock.

> [!success]- Answer
> Ignore (reboot or kill the stuck program), detect and fix (find cycles in the wait-for graph, then kill a thread and take its resources, or roll back), or prevent (write the program so a cycle can never form).

---

## 8. Model Checking

**Q8.1 [Concept]** Define safety and liveness. Classify (a) no two threads in the critical section, (b) every request is eventually granted, (c) no deadlock.

> [!success]- Answer
> Safety: something bad never happens (no path from the start reaches a bad state). Liveness: something good eventually happens (every execution reaches it). (a) safety, (b) liveness (and it also needs fairness, or threads can starve), (c) safety: a deadlock is a reachable state with no moves.

**Q8.2 [Concept]** What does a model checker need, and what does it report when a property fails?

> [!success]- Answer
> A set of states, the initial state, transitions, and a property saying which states are bad. It explores every reachable state (within bounds) and, on failure, reports the path: a schedule that reproduces the bug.

**Q8.3 [Concept]** List four ways model checkers shrink the interleaving state space.

> [!success]- Answer
> Merge equal states (hash table of visited states), model threads not cores, symmetry (identical threads are interchangeable), abstraction (keep only what the property depends on), consider switches only at synchronization points (safe Rust has no data races, so local work cannot affect other threads), plus partial order reduction and bounding preemption. The rule: drop an execution only if it cannot change whether the property fails.

**Q8.4 [Concept]** What does Loom check and miss? How does Shuttle differ?

> [!success]- Answer
> Loom runs the closure once per schedule using its own threads, locks, atomics, and channels, checks atomic memory ordering and leaks, and gives a replayable failing schedule. Bounds on preemption and branches skip some schedules. It misses `std` types it does not replace, I/O, the OS, and some weak-memory behavior. A pass is evidence within the model, not proof. Shuttle usually runs many random schedules instead of all of them, scales to bigger programs, and also proves nothing.

**Q8.5 [Concept]** What is a race condition in the model-checking sense, and how do you tell the checker what is bad?

> [!success]- Answer
> Different schedules produce different outcomes (the outcome depends on interleaving). You declare the bad state with assertions (`assert!(...)`), for example that `c` may end as 0 or 1, and the checker finds a schedule that violates it.

---

## 9. Coroutines and Channels

**Q9.1 [Concept]** List three limits of OS threads that coroutines address.

> [!success]- Answer
> Heavy memory (each thread has a 2 to 8 MB kernel-managed stack, so tens of thousands exhaust memory); costly kernel transitions (Ring 3 to 0 via interrupts and syscalls, with pipeline flushes and TLB invalidation); and preemptive interference (arbitrary preemption means every shared access needs heavy synchronization). Coroutines switch in user space with a few register saves, and they switch only at explicit points.

**Q9.2 [Concept]** What happens if a coroutine runs `while(1) {}` with no `yield()`?

> [!success]- Answer
> Starvation: there is no preemption, so the worker thread stays locked in that routine and every other coroutine in `ready_q` never runs. Cooperative runtimes rely on the programmer contract to yield or block.

**Q9.3 [Concept]** Compare stackful vs stackless coroutines, symmetric vs asymmetric, and lazy vs eager spawn.

> [!success]- Answer
> Stackful (this runtime): any nested function can call `yield()`. Stackless (Rust `async`/`await`): only top-level async state machines can suspend. Asymmetric: separate `spawn`/`resume` and `yield` to a central scheduler. Symmetric: a direct `yield_to(target)`. Lazy spawn: enqueue the child and the parent keeps running. Eager spawn: enqueue the parent and immediately switch to the child.

**Q9.4 [Trace]** `main` calls `spawn(worker)` where `worker` prints "B" and returns, then `main` prints "A" and calls `join`. What is printed under lazy spawn and under eager spawn?

> [!success]- Answer
> Lazy: the child is only enqueued, so `main` prints A, then `join` blocks and the child prints B: "A B". Eager: `main` goes to `ready_q` and the child runs immediately, printing B, then `main` resumes and prints A: "B A". This is why unsynchronized shared state gives output that depends on the spawn policy.

**Q9.5 [Concept]** Why is the `struct Routine`'s `saved_stack_pointer` at offset 0? What else is in the struct?

> [!success]- Answer
> `routine_switch.S` loads and stores the stack pointer directly through the struct pointer (`(%rdi)`, `(%rsi)`) with no offset arithmetic, so the field must be first. The struct also holds the private stack (`private_stack[4096]` = 32 KB), `next_in_queue` (linked list for `ready_q` and channel queues), `channel_data`, `has_terminated`, and `return_val`.

**Q9.6 [Trace]** Walk through `routine_switch(next)` step by step. Why only six registers, and why does `ret` jump into the other routine?

> [!success]- Answer
> (1) Push `%r12, %r13, %r14, %r15, %rbx, %rbp` on the current stack. (2) Save `%rsp` into `current_routine->saved_stack_pointer`. (3) Load `%rsp` from `next->saved_stack_pointer`. (4) Set `current_routine = next`. (5) Pop `%rbp, %rbx, %r15, %r14, %r13, %r12` from the new stack in LIFO order. (6) `ret`. Only callee-saved registers are saved, because the System V ABI says caller-saved registers (`%rax, %rcx, %rdx, %rsi, %rdi, %r8` to `%r11`) were already spilled by whoever called `routine_switch`. `%rip` is never pushed by hand: the `call` pushed the return address on the old stack, and after the stack pivot `ret` pops the new stack's saved return address into `%rip`.

**Q9.7 [Concept]** Why does each coroutine need its own stack?

> [!success]- Answer
> A coroutine can suspend midway through nested calls, leaving live frames. On a shared stack another coroutine's frames would overwrite them. Each needs its own stack to preserve locals, call frames, and register state across switches. Fixed heap buffers also risk silent overflow into adjacent memory.

**Q9.8 [Code]** Describe `send` and `receive` on an unbuffered channel for each case (receiver waiting, no receiver; sender waiting, no sender; channel terminated).

> [!success]- Answer
> `send`: if `blocked_receivers` is non-empty, pop a receiver, write the data into its `channel_data`, push it on `ready_q`, and continue. Otherwise, store data in `current_routine->channel_data` and `yieldOnto(&ch->blocked_senders)`. `receive`: if `has_terminated`, return `return_val` immediately. If `blocked_senders` is non-empty, pop a sender, take its `channel_data`, push the sender on `ready_q`, and return the data. Otherwise `yieldOnto(&ch->blocked_receivers)` and, upon waking, return `current_routine->channel_data`.

**Q9.9 [Concept]** What is the difference between `yield()` and `yieldOnto(q)`?

> [!success]- Answer
> `yield()` puts `current_routine` back on the global `ready_q`, so it is still runnable. `yieldOnto(q)` puts it on a specific wait queue (such as `blocked_senders`), so it is not runnable until another routine moves it to `ready_q`. Both then dequeue the next runnable routine and call `routine_switch`.

**Q9.10 [Concept]** What does it mean that a channel enforces a happens-before ordering? Use the `MY_GLOBAL` example.

> [!success]- Answer
> `worker` sets `MY_GLOBAL = 2` then `send(c, null)`; `main` does `recv(c)` then prints. Because `recv` blocks until the `send`, the write strictly happens-before the read, so it always prints 2. Without the channel, the output depends on scheduling (prints 1 or 2).

**Q9.11 [Concept]** Why does `receive` on a finished coroutine's channel keep returning its return value (latching)? What would go wrong otherwise?

> [!success]- Answer
> The entry stub records `ch->return_val`, sets `has_terminated = true`, and moves any blocked receivers to `ready_q`. Later receives take the fast path and return the value without blocking, like a resolved future. Without latching, a second `receive` would wait for a sender that can never exist (the routine has exited and its stack is gone), deadlocking `main`.

**Q9.12 [Code]** 100 workers must not start until `main` finishes initialization. Give two ways to do this with channels.

> [!success]- Answer
> Pass a shared barrier channel; each worker starts with `receive(barrier_ch)` and blocks. Option 1: `main` sends `NULL` 100 times, releasing one worker per send. Option 2 (constant space and time): latch the channel (terminate it, for example by returning from a coordinator routine) so `has_terminated = true`: all blocked receivers move to `ready_q` and all future receives pass without blocking.

**Q9.13 [Concept]** What is the pointer-ownership hazard of `SendableData = void*`?

> [!success]- Answer
> If a sender passes a heap pointer and both sender and receiver later `free()` it (or the sender keeps using it), you get a double free or a dangling pointer. Ownership must transfer linearly: after `send`, the sender must not dereference or free it. This is exactly what Rust's ownership and moves enforce at compile time.

---

## 10. Implementing Threads and Synchronization Primitives

**Q10.1 [Concept]** How do you turn a coroutine runtime into a thread runtime? What new bug does this create?

> [!success]- Answer
> Make `yield()` happen automatically: a timer interrupt (the LAPIC, one per core, firing every quantum) forces the running thread to yield. The bug: the ready queue (shared mutable data) can be corrupted if the interrupt arrives while `yield()` is mid-update. The modern view: we had shared mutable data without synchronization, so check all shared mutable data, not just code that looks dangerous.

**Q10.2 [Trace]** What does an x86 CPU do on an interrupt, and what are `cli` and `sti`?

> [!success]- Answer
> It finishes the current instruction, saves the interrupted instruction pointer and flags on the stack, looks up the handler by interrupt number in the Interrupt Descriptor Table (IDT), and jumps to it. While the handler runs, interrupts are disabled; return re-enables them. `cli` disables (masks) interrupts and `sti` enables (unmasks) them. Re-enable only if they were on before, so nested disables are not undone.

**Q10.3 [Concept]** Why is disabling interrupts enough on one core but not on many?

> [!success]- Answer
> Disabling interrupts stops preemption only on this core. With several cores, another core can run the same code at the same time and touch the ready queue in parallel, so we need atomics and spinlocks for cross-core exclusion.

**Q10.4 [Concept]** Name three atomic read-modify-write instructions and what each does.

> [!success]- Answer
> test-and-set: set the value and return the old one. compare-and-swap: set the value only if the old value equals an expected one, and report whether it did. fetch-and-add: add to the value and return the old one. (On x86: `xchg`, `cmpxchg`, `xadd`.)

**Q10.5 [Code]** Write a CAS spinlock. What can go wrong with a spinlock?

> [!success]- Answer
> ```cpp
> std::atomic<int> flag{0};
> void lock() {
>     int expected = 0;
>     while (!flag.compare_exchange_strong(expected, 1)) { expected = 0; pause(); }
> }
> void unlock() { flag.store(0); }
> ```
> A failed CAS overwrites `expected`, so reset it. `pause` makes spinning polite. Never: create a cyclic dependency, call `lock()` twice on the same lock (spins forever on itself), call `yield` while locked, or forget `unlock`. It wastes energy, so use it only for short critical sections.

**Q10.6 [Concept]** Why does the kernel need an interrupt-safe spinlock (ISL) rather than a plain spinlock?

> [!success]- Answer
> If a thread holds a plain spinlock and an interrupt handler on the same core tries to take it, the handler spins forever: the holder cannot run until the handler returns. The ISL also disables interrupts while the lock is held (`spin_lock_irqsave`).

**Q10.7 [Code]** In `InterruptSafeLock::Lock()`, why re-enable interrupts to the prior state before `pause()` and disable again? In `Unlock()`, why read `was_enabled` into a local before releasing?

> [!success]- Answer
> While waiting, the core should still take interrupts, so it restores the previous interrupt state around `pause()` and disables them again before retrying the exchange. In `Unlock`, after `taken.set(false)` another thread can acquire the lock and overwrite `was_enabled`, so read it into a local first, release the flag, then restore interrupts.

**Q10.8 [Concept]** Why can the scheduler's lock not be a regular mutex?

> [!success]- Answer
> Waiting on a mutex means switching to another thread, which goes through the ready queue, the very thing the lock protects. The ISL is the primitive's primitive; everything else is built on it.

**Q10.9 [Trace]** In `unsafe2_receive`, the receiver unlocks before `block_on`. Show how both threads end up blocked forever.

> [!success]- Answer
> Receiver locks, sees no blocked senders, and unlocks. Before it runs `block_on`, it is interrupted. A sender locks, sees no blocked receivers (the receiver is not yet queued), unlocks, and blocks on `blocked_senders`. The receiver resumes and blocks on `blocked_receivers`. Both are asleep and neither can wake the other. This is a time of check to time of use (TOCTOU) bug.

**Q10.10 [Concept]** Why does holding the lock while blocking (attempt 3) fail, and what is the fix?

> [!success]- Answer
> The sleeping thread holds `ch->isl` (with interrupts off), so every other `send` or `receive` on that channel spins forever; the only thread that could unlock is asleep. Fix: block and unlock atomically. `block_on2(queue, lock)` puts the thread on the waiter queue and releases the caller's lock inside the context switch, after the thread's registers are saved, so nobody can take the lock before the thread is queued.

**Q10.11 [Trace]** Explain the bug in `buggy_lock` and why `correct_lock` fixes it. When could an `if` be correct?

> [!success]- Answer
> `buggy_lock` uses `if (m->taken) block_on2(...)` then sets `taken = true`. When `unlock` wakes a blocked thread, it only goes on the ready queue; another thread can call `lock` first and take the mutex. When the woken thread runs, it sets `taken = true` anyway, putting two threads in the critical section. `correct_lock` uses `while (m->taken)`, rechecking after every wake-up (and re-taking the ISL since `block_on2` released it). An `if` suffices with direct hand-off: `unlock` wakes the waiter as the new owner with `taken` staying true, so nobody can sneak in (at the cost of no spurious wake-ups).

**Q10.12 [Concept]** Semaphore vs mutex: how are they related and what is the key difference?

> [!success]- Answer
> A semaphore is a counter of resources with atomic `down` (wait until > 0, subtract 1) and `up` (add 1, wake a waiter). A mutex is a binary semaphore (count 1). But a semaphore has no owner: any thread can `up`, while a mutex must be unlocked by the thread that locked it. A semaphore is the building block from which the other primitives can be built (they are equally expressive).

**Q10.13 [Code]** Design a bounded buffer with semaphores. What is the order of operations for a producer, and why do we take the mutex after `down`?

> [!success]- Answer
> Two semaphores: `free_slots` (initially $N$) and `filled_slots` (initially 0). Producer: `down(free_slots)`, write at `w` and advance, `up(filled_slots)`. Consumer: `down(filled_slots)`, read at `r` and advance, `up(free_slots)`. With multiple producers (or consumers), add a mutex around the write to `buf[w]` and the update of `w`. Take the mutex after `down`: blocking on slots while holding the mutex would stall the other producer for nothing.

**Q10.14 [Concept]** Why use `while` rather than `if` around `Condvar::wait`? What does `wait` do to the lock?

> [!success]- Answer
> Being woken means something changed, not that the condition is now true: another thread may have taken the work first, and some systems also have spurious wake-ups. So re-check in a `while`. `wait` needs the held mutex guard, releases the lock while sleeping, and hands the guard back when it wakes.

**Q10.15 [Concept]** Compare Mesa-style and Hoare-style monitors.

> [!success]- Answer
> Mesa: `signal` only wakes a waiter, which must recheck the condition (the `while` rule). Hoare: `signal` hands the mutex straight to the waiter, so nobody changes the condition first and an `if` is enough (like direct hand-off).

**Q10.16 [Trace]** Explain priority inversion and the fix.

> [!success]- Answer
> High-priority A waits for a lock held by low-priority B. B rarely gets a core because a medium-priority thread M keeps running, so A effectively waits for M too. Fix: priority inheritance: while B holds a lock A wants, B runs at A's priority.

**Q10.17 [Concept]** Busy waiting vs blocking: costs of each?

> [!success]- Answer
> Spinning reacts at once but wastes cores and energy. Blocking lets the core run other work, but a woken thread runs only when the scheduler gets to it, so latency is unpredictable. Some implementations spin briefly then block.

**Q10.18 [Concept]** Why are synchronization primitives implemented in kernel mode?

> [!success]- Answer
> Implementing them needs interrupt disabling so the check-and-update of the primitive's state is not split by a context switch. User code must not be allowed to disable interrupts, since malicious code could disable them and never give the CPU back.

---

## 11. Rust Basics: Ownership, Borrowing, Types

**Q11.1 [Concept]** Rust's three categories of code and who checks each (C vs Rust)?

> [!success]- Answer
> Invalid (syntax and type errors): the compiler in both. Valid but unsafe (undefined behavior, data races, null derefs): tests, maybe, in C; the compiler in safe Rust. Valid and safe (correct logic, edge cases handled): tests in both. Rust moves the line between unsafe and safe from tests to the compiler, but deadlocks and logic bugs are still yours.

**Q11.2 [Concept]** State the reference rules and say how they rule out data races.

> [!success]- Answer
> Any number of shared references `&T` (nobody writes), or exactly one `&mut T`, never both at once; you cannot write through `&T`. A data race needs a concurrent write plus another access, and that combination cannot be written in safe code. A `&mut` can be passed where `&` is expected.

**Q11.3 [Concept]** State the ownership rules. What does a move do, and when does `Copy` apply?

> [!success]- Answer
> Every value has an owner, there is one owner at a time, and when the owner goes out of scope the value is dropped (RAII). A move transfers ownership on `b = a` or `f(a)`; `a` can no longer be used. If the type is `Copy` (scalars, a plain memcpy), the value is copied and `a` stays usable. Other types duplicate with `clone`.

**Q11.4 [Compile?]** Does this compile? Why?
```rust
let s = String::from("hi");
let t = s;
println!("{s}");
```

> [!success]- Answer
> No. `String` owns heap memory and is not `Copy`, so `let t = s` moves it. Using `s` afterward is a use-after-move error.

**Q11.5 [Compile?]** Does this compile? Fix it.
```rust
let mut count = 0;
let mut inc = || count += 1;
println!("{count}");
inc();
```

> [!success]- Answer
> No. `inc` holds a `&mut count` that lasts until its last use, so the shared borrow in `println!` before `inc()` conflicts. Fix: call `inc()` first, then print (the borrow ends at its last use).

**Q11.6 [Concept]** Why does Rust have no exceptions, and what do `Result` and `?` do? When do `unwrap` and `expect` panic?

> [!success]- Answer
> An exception would jump past the code that owns and cleans up values, breaking the ownership model. Fallible functions return `Result<T, E>` (`Ok` or `Err`) and the caller must handle both. `?` is shorthand for the `match`: return the `Err` to the caller early, otherwise unwrap the `Ok`. `unwrap` panics on `Err`; `expect` panics with a supplied message. Errors a caller should handle belong in `match` or `?`.

**Q11.7 [Concept]** How does `Option<T>` differ from a null pointer? What are a slice and the difference between `String` and `&str`?

> [!success]- Answer
> `Option` is `Some(T)` or `None`, and you must handle both cases before using the value, so it cannot be dereferenced by mistake. A slice `&[T]` is a view (pointer plus length) into an array, with no copying, and lets the compiler check bounds. `String` is an owned, growable, heap-allocated UTF-8 string (passing it moves it); `&str` is a borrowed string slice, and literals live in read-only data. A `String` converts to `&str` by borrowing.

**Q11.8 [Code]** What does `fn pick<'a>(x: &'a i32, y: &'a i32) -> &'a i32` promise? Why can you not mutate `x` or `y` while the result is alive?

> [!success]- Answer
> The result is valid for at least the minimum of the lifetimes of `x` and `y` (the guarantee is only the minimum, nothing longer). The compiler cannot tell at compile time which input the result points into, so both inputs stay borrowed while the result lives. Mutating either would be a mutation while another reference may be reading, which is exactly the data-race pattern the borrow checker excludes.

**Q11.9 [Concept]** What is a lifetime, and what does `'static` mean?

> [!success]- Answer
> A lifetime is the span of the program during which a reference is valid. It can be no longer than the lifetime of the value it borrows, or the reference would dangle. `'static` means valid for the whole program (like string literals in read-only data).

**Q11.10 [Concept]** Explain enums and `match` exhaustiveness. Why is that useful?

> [!success]- Answer
> An enum value is exactly one of several variants, and variants can carry data (a tagged union: the tag records which variant the data belongs to). `match` must cover every variant, so adding a variant later turns every incomplete `match` into a compile error and shows exactly where to update code.

---

## 12. Traits, Closures, and Dispatch

**Q12.1 [Code]** What does the trait bound do in `fn introduction<T: Animal>(animal: T)`? What does the compiler generate?

> [!success]- Answer
> It guarantees `T` implements `Animal`, so calling `animal.say_hi()` is allowed (without the bound, the compiler errors because not every `T` has `say_hi`). The compiler generates one copy of `introduction` per concrete type (static dispatch), so each call is direct and can be inlined. We should use the minimum bounds that make the body compile.

**Q12.2 [Concept]** What are marker traits? Give examples including `Copy`, `Sized`, `Send`, `Sync`.

> [!success]- Answer
> Traits with no methods that say something about a type. `Copy`: copying is a plain byte copy and assignment copies instead of moving (derive it, with `Clone`, only if all fields are `Copy`). `Sized`: size known at compile time (`str`, `[T]`, `dyn Trait` are not). `Send`/`Sync`: thread-safety promises, implemented automatically when all fields have them.

**Q12.3 [Concept]** What does `Drop` do and how do you drop early?

> [!success]- Answer
> `drop(&mut self)` is the destructor, run when a value goes out of scope (how `Vec` frees its buffer). You never call `t.drop()` yourself. To drop early use `std::mem::drop(x)`, which takes ownership of its argument so it is dropped when the function returns.

**Q12.4 [Code]** What is the one method you must write to implement `Iterator`? What does `for` do with it, and why are iterators lazy?

> [!success]- Answer
> `fn next(&mut self) -> Option<Self::Item>`, returning `Some(item)` or `None` when done (the `Item` type is an associated type). A `for` loop calls `next` until `None`, and you get dozens of methods for free. Each `next()` call does one step, which is why iterators are lazy.

**Q12.5 [Concept]** How does a closure capture variables? Fill in the capture mode.

| Closure body | Captures |
|---|---|
| `\|\| println!("{x}")` | ? |
| `\|\| x += 1` | ? |
| `\|\| x` (returns a `String`) | ? |
| `move \|\| println!("{x}")` | ? |

> [!success]- Answer
> `&x`, `&mut x`, `x` by value (moved), `x` by value (owned by the closure). Rust picks the least it needs, unless you write `move`. After a `move`, the original variable cannot be used outside the closure (ownership transferred).

**Q12.6 [Concept]** Explain `Fn`, `FnMut`, `FnOnce`: what each allows, how they relate, and which bound is most permissive when you ask for a closure.

> [!success]- Answer
> `Fn`: only reads captured data, callable many times. `FnMut`: mutates captured data, callable many times. `FnOnce`: may give away (move out) captured data, callable once. Every `Fn` is an `FnMut`, and every `FnMut` is an `FnOnce`. Writing a closure, `Fn` is the most restrictive to satisfy; as a trait bound, `F: FnOnce` is the most permissive since it accepts every closure. `submit` uses `FnOnce` because it runs each job exactly once.

**Q12.7 [Concept]** Compare static and dynamic dispatch (generics vs `dyn Trait`).

> [!success]- Answer
> Static (`T: Trait`, `impl Trait`): resolved at compile time, one copy of the function per type, direct and inlinable, deeper optimization, but no `Vec` of mixed types. Dynamic (`dyn Trait`): looked up at run time through a vtable, one copy of the function, allows `Vec<Box<dyn Animal>>` of mixed types, methods returning `Self` need `where Self: Sized`. Static is generally much better for speed (an enum with exhaustive `match` compiles to branches or a jump table, faster than vtable dereferences).

**Q12.8 [Concept]** Why can't you write `Vec<dyn Animal>`? What are the options?

> [!success]- Answer
> `dyn Animal` is not `Sized` (different animals have different sizes), and a trait is not a type, so a `Vec` cannot hold it by value. Use `Vec<&dyn Animal>` (borrowed, same size references), `Vec<Box<dyn Animal>>` (owned, each `Box` the same size), or `Vec<Rc<dyn Animal>>` (shared owners).

**Q12.9 [Concept]** What is in a `&dyn Animal`, and how does it differ from a C++ virtual object?

> [!success]- Answer
> A fat pointer: a pointer to the data plus a pointer to the vtable, which holds `drop`, `size`, `align`, and the trait's methods. The compiler builds one vtable per type used as a `dyn Animal`. In C++ the vptr is usually inside the object; in Rust the object stays a plain struct and the vtable pointer travels with the reference.

**Q12.10 [Code]** Why can a trait function `fn new(name: String) -> Self` break `dyn Animal`, and what is the fix?

> [!success]- Answer
> A function with no `self` cannot be called through a `dyn Animal` (it would not know which animal to make). Add `where Self: Sized`, which keeps `new` for real types like `Cow` and leaves it out of `dyn Animal` (which is never `Sized`).

---

## 13. Smart Pointers and Shared State

**Q13.1 [Concept]** Compare `Box<T>`, `Rc<T>`, and `Arc<T>`.

> [!success]- Answer
> `Box<T>`: a `T` on the heap with exactly one owner (a double free cannot happen; analogue of `unique_ptr`). `Rc<T>`: reference-counted shared ownership with a non-atomic count (cheap, single-thread only). `Arc<T>`: the same with an atomic count, safe to clone and drop across threads, at the cost of atomic operations. The value is freed when the count hits 0.

**Q13.2 [Concept]** Why can't `Rc` cross threads? Define `Send` and `Sync`.

> [!success]- Answer
> The `Rc` count is a plain increment, so two threads updating it concurrently would race. `Send`: values can be moved to another thread (about transferring ownership). `Sync`: `&T` can be shared between threads; `T: Sync` iff `&T: Send` (about sharing references). `Rc` is neither.

**Q13.3 [Concept]** Fill in Send/Sync for `Rc<T>`, `RefCell<T>`, `Mutex<T>`, `Arc<T>`, and explain each.

> [!success]- Answer
> `Rc<T>`: neither (non-atomic count). `RefCell<T>`: `Send` if `T` is, but not `Sync`: only one thread at a time may use it, but two threads would race on its borrow count. `Mutex<T>`: `Send` if `T: Send`, and `Sync`, since the lock serializes access. `Arc<T>`: `Send` and `Sync` only if `T` is `Sync` (and `Send`), because each clone hands out a `&T`. A `MutexGuard` is not `Send`.

**Q13.4 [Code]** Write the bounds of `thread::spawn` and explain each of `FnOnce`, `Send`, `'static`.

> [!success]- Answer
> ```rust
> pub fn spawn<F, T>(f: F) -> JoinHandle<T>
> where F: FnOnce() -> T + Send + 'static, T: Send + 'static
> ```
> `FnOnce`: the closure runs once. `Send`: everything the closure captures can be transferred to the new thread. `'static`: the closure holds no references that could expire, since the spawned thread may outlive the function that created it.

**Q13.5 [Compile?]** Does this compile? Fix it.
```rust
let v = vec![1, 2, 3];
let h = thread::spawn(|| println!("{v:?}"));
h.join().unwrap();
```

> [!success]- Answer
> No. The closure borrows `v`, but `spawn` requires `'static`, and the thread could outlive `v`. Fix: `move ||` so the closure owns `v`; or use `thread::scope`, which joins all its threads before returning and so lets threads borrow locals.

**Q13.6 [Concept]** What does `thread::scope` guarantee and how is it different from `spawn`?

> [!success]- Answer
> It joins every thread it starts before it returns, so inner threads may borrow local data (like C++ `std::jthread`). Compare `thread::spawn`, where the thread could outlive the caller, hence `'static`. The compiler still stops races: modifying `name` inside the scope while threads share it is an error.

**Q13.7 [Code]** Show how to share and mutate a counter across threads. Why does `lock()` return a `Result`, and what does dropping the guard do?

> [!success]- Answer
> ```rust
> let a = Arc::new(Mutex::new(1));
> let b = a.clone();
> thread::spawn(move || { let mut g = b.lock().unwrap(); *g += 1; });
> ```
> `Arc` shares ownership, `Mutex` provides interior mutability with a lock. `lock()` returns `Err` if a thread panicked while holding the lock (the mutex is poisoned: the guard dropped and the lock released, but data may be half-updated), and `unwrap` turns that into a panic instead of silently using bad data. Dropping the `MutexGuard` unlocks.

**Q13.8 [Concept]** In what way is Rust's `Mutex<T>` safer than a C mutex?

> [!success]- Answer
> In C the mutex and the data it protects are separate, and nothing stops code from touching the data without the lock. In Rust the lock holds the data: `lock()` is the only way to reach it, and the guard acts like `&mut T`.

**Q13.9 [Concept]** What is interior mutability? What does `RefCell` do and when does it panic?

> [!success]- Answer
> Changing a value through a shared reference. `RefCell<T>` enforces the borrow rules at run time: through `&RefCell<T>`, `borrow()` gives a shared borrow if no one holds a mutable one, and `borrow_mut()` gives a mutable borrow if no one holds any; otherwise it panics. Each borrow is a guard, and the cell counts live borrows (decrementing as guards drop). Inside it uses `unsafe`, and the run-time count keeps it correct.

**Q13.10 [Concept]** Fill in the one-thread to many-thread counterparts: `Rc`, `RefCell`, `Cell`.

> [!success]- Answer
> `Rc<T>` to `Arc<T>` (atomic count); `RefCell<T>` to `Mutex<T>` / `RwLock<T>` (a real lock); `Cell<T>` to atomics (`AtomicUsize`, etc., atomic instructions).

**Q13.11 [Code]** Why does the `Condvar` example use `while !*r { r = cv.wait(r).unwrap(); }`?

> [!success]- Answer
> `wait` takes the guard, releases the lock while the thread sleeps, and returns the guard on wake. The `while` rechecks the condition after each wake-up because a wake-up does not guarantee the condition holds (another thread may have changed it, or a spurious wake-up occurred).

**Q13.12 [Concept]** What does safe Rust guarantee, and what can still go wrong?

> [!success]- Answer
> No dangling or null references, no data races, no use-after-free or double free, no reads past the end of an array (it panics). Still possible: deadlocks, leaks, panics, and logic bugs. Raw pointers can be created safely but dereferencing needs `unsafe`, where a mistake is undefined behavior.

---

## 14. Homework 7: ThreadPool

**Q14.1 [Concept]** Describe the ThreadPool design. Which end of the queue do workers pull from, and where does submitted work go?

> [!success]- Answer
> Workers pull Work from the front of a shared work queue; work that submits more work pushes it to the back. Idle threads take the next item, which is the dynamic pull model, so load balances itself. The queue is a `VecDeque<Work>` inside a `Mutex<ThreadpoolState>`, together with an `is_stopping` flag, and a `CondVar` (`blocked_thread_waker`) wakes sleeping workers.

**Q14.2 [Concept]** Why is `type Work = Box<dyn FnOnce() + Send + 'static>`? Justify `Box<dyn ...>`, `FnOnce`, `Send`, `'static`.

> [!success]- Answer
> Each closure has a unique type and size (depends on captures), so it is `!Sized` and cannot sit directly in a queue; `Box<dyn ...>` gives a uniform sized element. `FnOnce` is the most permissive bound and each job runs once. `Send`: the closure moves to another thread, so it must not capture non-`Send` types like `Rc`. `'static`: it must not capture references that could expire before a worker runs it.

**Q14.3 [Code]** `submit` takes `F: FnOnce() -> R` but the queue holds `FnOnce()`. How is the result returned?

> [!success]- Answer
> Create an `mpsc` channel `(tx, rx)`. Wrap `f` in a closure that calls `f()` and sends the result on `tx`. Push the wrapper on the back of the queue, notify a blocked worker, and return a `JobHandle<R>` holding `rx`. The wrapper has type `FnOnce()`, so it fits the queue.

**Q14.4 [Concept]** Why does `JobHandle::join` behave differently from inside a worker thread, and how does it know?

> [!success]- Answer
> From outside the pool it just blocks until the value is ready. From a worker it should run other work while waiting: if workers simply blocked in `join`, every worker could end up blocked while the work they wait on sits in the queue with nobody to run it. It knows via thread-local state: `MY_THREADPOOL: RefCell<Option<Arc<...>>>`, which is `Some` only in workers. (It is like a user-space context switch.)

**Q14.5 [Code]** Write the worker loop (pseudocode). Why the `while` around the condvar wait?

> [!success]- Answer
> ```text
> loop:
>     lock state
>     while queue empty and not is_stopping: wait on cv (releases the lock)
>     if queue empty and is_stopping: return
>     work := queue.pop_front(); unlock; work()
> ```
> The `while` rechecks because another worker may have taken the work first, and wake-ups can be spurious. The work runs after unlocking, so other workers are not blocked during execution.

**Q14.6 [Concept]** Contrast `drop` and `cancel_pending`.

> [!success]- Answer
> Both let currently running jobs finish and join all workers. `drop` lets every job still on the queue run to completion (graceful shutdown: set `is_stopping`, wake all workers, join). `cancel_pending` takes `self`, clears the queue so pending jobs never run, and their `join()` returns `None`.

**Q14.7 [Concept]** Why must `drop` wake all workers?

> [!success]- Answer
> A worker blocked on the condvar only checks `is_stopping` when it wakes. If you set the flag without notifying, sleeping workers never see it and `join` on them hangs.

**Q14.8 [Concept]** What is `thread_local!` and why can you only access it through `with()`?

> [!success]- Answer
> Like a global variable, but each thread has its own copy, destroyed when the thread stops. Because any code in the thread can reach it, you cannot hand out `&mut`; wrap it in a `RefCell` for interior mutability (it panics on a second mutable borrow). Access only through `with()` so a reference cannot be given to another thread, where it would dangle after the owning thread's copy is destroyed.

---

## 15. Cuckoo Hashmap

**Q15.1 [Concept]** How does a cuckoo hashmap work and why is lookup $O(1)$?

> [!success]- Answer
> Each key hashes to 2 distinct buckets with 2 hash functions, and the key can only live in one of them, so lookup checks at most 2 buckets. On insert, if both are full, kick out an occupant and relocate it to its other bucket, recursively.

**Q15.2 [Concept]** What is an insertion loop and how do insertion paths avoid it?

> [!success]- Answer
> Kicked entries keep displacing each other and never settle. Compute the insertion path (the chain of buckets we would displace through) first; if it does not finish within `max_displacements`, assume an endless loop, and try the other starting bucket. If both loop, double the number of buckets and/or generate new hash functions. Only insert once a finishing path is known.

**Q15.3 [Concept]** Why shift elements along the path from right to left?

> [!success]- Answer
> Going right to left, each moved element lands in an empty bucket that is one of its own two buckets, so the table is valid after every step. Going left to right requires thinking about aborting (pushing an element out when it has nowhere to go).

**Q15.4 [Code]** How do you make concurrent inserts deadlock-free? What invariant can you rely on?

> [!success]- Answer
> Take locks in a global order (never try to lock a lower index while holding a higher one), holding at most 2 locks at a time. You can force an order by bucket index, hashing, or the address of the mutex. Without a global order you need deadlock detection and abort. Since other threads move elements, all you can assume is that an element is in one of its 2 buckets, as long as everyone preserves that invariant.

**Q15.5 [Trace]** Why must you lock both the source and destination buckets when moving an element along the path, and what do you check?

> [!success]- Answer
> Otherwise another thread might insert into the destination, leaving both buckets full so your element has no home. Also confirm the destination really is one of the element's 2 buckets; if not, the insertion path is no longer valid, so retry with a new path.

**Q15.6 [Concept]** Why test with Loom, and why prefer an enum over a trait object for dispatch?

> [!success]- Answer
> Loom varies the order in which threads pass synchronization points (such as `lock()`), exhaustively exploring schedules to reproduce rare bugs while skipping equivalent executions, but needs Loom's own `Mutex`, threads, etc. Enum with exhaustive `match`: static dispatch, all types known at compile time, no vtable lookup (branches or jump table), and the compiler shows where updates are needed.

---

## 16. Mixed and Synthesis Questions

**Q16.1 [Concept]** A data race, a race condition, and a deadlock: define each and say which Rust's type system prevents in safe code.

> [!success]- Answer
> Data race: unsynchronized conflicting memory accesses (two threads, same address, one writes, no happens-before); prevented by safe Rust via the `&`/`&mut` rules, `Send`/`Sync`, and `Mutex`. Race condition: a higher-level semantic bug where the outcome depends on scheduling (different schedules, different outcomes); not prevented (a `Mutex` can still be used in a logically wrong order). Deadlock: a cycle of threads each waiting on the next; not prevented (safe Rust still allows deadlocks, leaks, panics, and logic bugs).

**Q16.2 [Concept]** Trace the layers from a timer tick to a correct `Mutex::lock` in a user program. Name the pieces.

> [!success]- Answer
> The LAPIC timer interrupt triggers preemption, so a coroutine-like `yield` becomes preemptive and threads exist. The ready queue is shared mutable state, so protect it with an ISL (atomic exchange plus interrupts disabled), which is the primitive's primitive. A blocking primitive (mutex, channel) is then an ISL plus a queue of blocked threads, using atomic block-and-unlock so no wakeup is lost. A mutex re-checks `taken` in a `while` loop. User code gets a mutex (not an ISL or spinlock), and in Rust the lock holds the data.

**Q16.3 [Concept]** You need to parallelize an image pipeline (read, blur, write). Pick a decomposition, justify it with the scaling laws, and name two hazards.

> [!success]- Answer
> A hybrid: functional pipeline (read, blur, write) with the blur stage using domain decomposition into strips, with neighbor overlap (halo) for edge pixels. Throughput is bounded by the slowest stage ($1/\max T_i$), so parallelize the bottleneck. Reading and writing are the serial fraction (Amdahl caps speedup at $1/f$). Hazards: bubbling from stage imbalance, stragglers with static block partitions on skewed images (use dynamic pull with enough granularity), false sharing on strip boundaries, and boundary-data races (use a barrier between phases or copy halos).

**Q16.4 [Concept]** "My program runs correctly 10,000 times in testing, so it is race-free." Respond.

> [!success]- Answer
> The number of schedules is astronomical ($\binom{40}{20} \approx 1.4 \times 10^{11}$ for two 20-instruction threads), and most run correctly; the bad ones need rare preemptions or weak-memory behavior (on x86 even the "impossible" `0 0` of store buffering occurred in 888,393 of 10^6 rounds). Testing gives weak evidence. Use systematic exploration (Loom, Shuttle), which is still evidence within a model rather than proof, plus designs that rule out races by construction (ownership, locks holding data).

**Q16.5 [Concept]** For each tool, say when you would use it: barrier, mutex, `RwLock`, channel, atomic, `Condvar`, semaphore, spinlock.

> [!success]- Answer
> Barrier: phased computation where all threads must finish a phase. Mutex: protecting a critical section on shared data. `RwLock`: read-heavy data (many readers or one writer). Channel: pass data between stages with no shared mutable state (functional decomposition, CSP). Atomic: a single integer or flag, such as a counter. `Condvar`: wait until a condition holds (work available, stop flag), always with a mutex and a `while` loop. Semaphore: a counted resource, such as slots in a bounded buffer. Spinlock: only very short critical sections, mainly scheduler code, not user code.

---

## Industry Standard Terms

| Course Term | Industry / Standard Term |
|---|---|
| Specialization / scale-up | Task parallelism / data parallelism |
| Neighbor overlap | Halo exchange / ghost cells |
| Straggler | Tail latency bottleneck |
| Rendezvous channel | Zero-capacity (unbuffered) channel |
| ISL | `spin_lock_irqsave` |
| `Work` / `JobHandle` | Task / future |
| Loom, Shuttle | Systematic concurrency testing |

## Related

- [[Concurrency, Parallelism, and Rust/Index|Concurrency, Parallelism, and Rust: Index]]: master navigation hub
- [[Concurrency, Parallelism, and Rust/Homework Projects/Threadpool|Threadpool]] and [[Concurrency, Parallelism, and Rust/Homework Projects/Cuckoo Hashmap|Cuckoo Hashmap]]: homework-driven notes
