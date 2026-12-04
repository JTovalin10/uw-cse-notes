# Concurrency, Parallelism, and Rust: Store Buffers

A **store buffer** is a small queue between a core and its cache. A store waits in it while the core keeps running. This is the hardware reason a core can see results that no interleaving of the threads could give (see [[Concurrency, Parallelism, and Rust/Memory Models/Memory Consistency|Memory Consistency]]).

---

## Why the Buffer Exists

- A store to a line this core does not own has to wait for the line (a `BusRdX` if the state is I, or a `BusUpgr` if the state is S, see [[Concurrency, Parallelism, and Rust/Memory Models/Cache Coherence|Cache Coherence]]).
- That wait can take **hundreds of cycles**.
- Without a buffer, every store to a shared line would freeze the core until the request finished.
- With a buffer, the core puts the store in the queue and keeps running.
- The cost: other cores see the store **late**.

---

## How It Works

The buffer is a **FIFO queue**. Each entry holds an address and a value.

### What Happens to `x.store(1)`

1. **The store enters the buffer** as an entry `(x, 1)`. The core moves on to its next instruction. Nothing is written to the cache yet.
2. **The cache gets the line.** If the line is not already in M or E, the cache sends `BusRdX` or `BusUpgr`. If the line is already in M or E, there is nothing to wait for.
3. **The oldest entry drains** once the line is in M or E. The value `1` is written into the cache line and the line is now M.
4. **Now other cores can see it.** Another core's `BusRd` finds the line in M, and M flushes the data.

Entries drain **in order**, oldest first. On x86-TSO this is why a store never passes an earlier store.

### What Happens to `r = x.load()`

The core looks in two places:

1. **Its own store buffer first.** If an entry for `x` is there, it uses the newest matching value (called **store forwarding**). This is why a thread always sees its own writes.
2. **Otherwise the cache** (and the bus on a miss).

The load **never waits for the buffer to empty**. So a load of `y` can run while `(x, 1)` is still waiting.

### The Rules

| Rule | Why it matters |
|---|---|
| My loads check my own buffer first | I always see my own writes |
| Other cores cannot see my buffer | Until a store drains, everyone else sees the old value |
| A later load does not wait for the buffer | A load of a different location can run before my store is visible |
| Entries drain oldest first | Stores become visible in program order (x86-TSO) |

```mermaid
flowchart LR
    CORE[Core] -->|store enters| SB[Store buffer: FIFO]
    CORE -->|load checks first| SB
    SB -->|oldest entry drains when line is M or E| CACHE[L1 cache]
    CORE -->|load, if not in the buffer| CACHE
    CACHE --> BUS[Bus: BusRd, BusRdX, BusUpgr]
```

---

## The Store-Buffering Example

```rust
// x = y = 0
// thread 0:            thread 1:
x.store(1, Relaxed);    y.store(1, Relaxed);
let r0 = y.load(Relaxed); let r1 = x.load(Relaxed);
```

| Step | Thread 0 | Thread 1 |
|---|---|---|
| (1) | `x.store(1)` waits in T0's buffer | `y.store(1)` waits in T1's buffer |
| (2) | `r0 = y.load()`: memory still has `y = 0`, so `r0 = 0` | `r1 = x.load()`: memory still has `x = 0`, so `r1 = 0` |
| (3) | buffer drains: `x = 1` reaches memory | buffer drains: `y = 1` reaches memory |

Both loads ran before either store was visible, so the result is `0 0`.

### Two Easy Mistakes

- **The load is not reading a corrupt value.** Each location is still coherent: `y` really was 0 in memory when the load ran. What breaks is the **order across two locations**. `x = 1` came first in T0's program, but nobody else could see it before T0's load of `y` ran.
- **The store does not need to be "flushed" to be correct eventually.** It always drains on its own. The problem is only that later loads can run before it drains.

---

## How `SeqCst` Fixes It

```rust
x.store(1, SeqCst);
let r0 = y.load(SeqCst);
```

- A `SeqCst` store makes the core **drain its buffer before any later load runs**.
- Then at least one thread's store is visible before the other thread's load, so `0 0` is impossible.
- A fence (`mfence`) does the same thing (see the fence example in [[Concurrency, Parallelism, and Rust/Memory Models/Memory Consistency|Memory Consistency]]).

### Why `Release` and `Acquire` Do Not Fix It

They stop earlier accesses from moving after a release, and later accesses from moving before an acquire. A **store followed by a load of a different location** is exactly the pair they still allow to reorder, so `0 0` stays possible.

### When You Need It

- `SeqCst` is for the case where each thread **writes one location, then reads another**, and the answer depends on seeing the other thread's write.
- It is not needed to make a single variable "see the right data": coherence already guarantees that for one location.
- A flag plus data handoff (message passing) needs only `Release` and `Acquire`.
- A lock also gives this guarantee.
- The name is `std::sync::atomic::Ordering::SeqCst`.

---

## Deep Dive

- The buffer is small (on the order of tens of entries). If it fills up, the core stalls until entries drain.
- On x86, a `SeqCst` store compiles to `xchg`, or to a `mov` followed by `mfence`; both wait for the buffer to drain. `Release` and `Acquire` need no instruction at all on x86, because x86 never reorders store with store or load with load.
- The store buffer is the whole x86 relaxation: it only lets a load go ahead of an earlier store to a different location. Weaker machines (PSO, ARM) add more reordering, covered in the four-kinds-of-reordering table in [[Concurrency, Parallelism, and Rust/Memory Models/Memory Consistency|Memory Consistency]].

---

## Industry Standard Terms

| Course term | Industry equivalent |
| :--- | :--- |
| Store buffer | Write buffer / store queue |
| Store forwarding | Store-to-load forwarding |
| Drain | Retire / commit the store to the cache |
| `mfence` | Full memory barrier (`dmb` on ARM) |
| Store buffering (SB) | SB litmus test |

---

## Related
- [[Concurrency, Parallelism, and Rust/Memory Models/Memory Consistency|Memory Consistency]]: SC, x86-TSO, and the other memory models
- [[Concurrency, Parallelism, and Rust/Memory Models/Cache Coherence|Cache Coherence]]: `BusRd`, `BusRdX`, `BusUpgr`
- [[Concurrency, Parallelism, and Rust/Writing Multithreaded Code/Memory Reordering and Fences|Memory Reordering and Fences]]
