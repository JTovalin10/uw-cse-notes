# Concurrency, Parallelism, and Rust: Cache Coherence

## Why Coherence

- Recall that each core has its own cache (L1 and L2) (see [[Concurrency, Parallelism, and Rust/Threads and Cores/Cache Topology and Scheduler Queues|Cache Topology and Scheduler Queues]]).
- **Cache coherence** keeps the private copies in agreement.
- We don't want inconsistency between the copies.

![[Cache Coherence Memory Model.png]]

- Keep this memory model in mind.

---

## Inside the Cache

- Caches are stored in **blocks**.
  - In most architectures the cache block is 64 bytes, and Apple's is 128 bytes.

![[Cache and Memory.png]]

- You can think of a cache as a set of lines, each holding a block. Each line needs metadata for bookkeeping:
  - **valid**: is the line's data usable, or out of date?
  - **dirty**: has the cache line been written to?
  - **tag**: which block does the line belong to?
- **Write-back**: a write changes the cached line (now dirty); memory is updated later, when the dirty block is evicted (a "write-back").
- **Write-allocate**: a write to a block not in the cache first reads the block in.

See [[Hardware & Software Interface/Cache/Cache Organization|Cache Organization]] for how lines are laid out.

---

## Without Coherence

![[without coherence exmaple.png]]

- Both caches have a copy of `x`, and so does memory.
- Core 0 writes `x = 5`. This only changes its local copy, and memory still has 0 (write-back).
- Core 1 reads `x`: a hit in its own copy, so it gets the stale 0.
- A lock would not help, as the lock's own state is cached the same way.

---

## What Coherence Guarantees

For each memory location:

- **Write propagation**: every write is eventually seen by every core's later reads.
- **Write serialization**: all cores see the writes to that location in the same order.
- **One location only**: coherence says nothing about the order in which a core sees writes to two different locations. That is **memory consistency** (see [[Concurrency, Parallelism, and Rust/Writing Multithreaded Code/Memory Reordering and Fences|Memory Reordering and Fences]] and [[Datacenter Systems/Server Memory Systems/Memory Consistency and Cache Coherence|Memory Consistency and Cache Coherence]]).

---

## Snooping: Every Cache Watches a Bus

- Each core's cache has to tell the others what it is doing, and the others have to listen so they can adjust their own copy.
- The caches share a **bus**. Every request goes on the bus, and every cache **snoops** (listens) to it.

![[Memory Bus Requests.png]]

---

## The Bus Requests

A core sends a bus request when it needs data it does not have, or when it must tell the other caches to drop their copies.

| Request | Plain meaning | Sent when | Fetches the data? | What the other caches do |
|---|---|---|---|---|
| `BusRd` | "I want to **read** this line. Give me a copy." | Read miss (state I) | Yes | They may keep their copies. M flushes and goes to S; E goes to S; S stays S |
| `BusRdX` | "I want to **write** this line. Give me a copy, and everyone else drop theirs." | Write miss (state I) | Yes | All copies go to I (M flushes first) |
| `BusUpgr` | "I already have this line and want to **write** it. Everyone else drop theirs." | Write hit while in S | **No**, I already have it | S copies go to I |

- **Flush** is not a request, it is a reply: a cache holding the line in M puts the data on the bus so the requester gets the correct value, and memory is updated at the same time.

### BusRd vs BusRdX

- Both fetch the data. The difference is **what the core is going to do with it**.
- `BusRd` is for reading, so other caches can keep their copies and everyone ends up in S.
- `BusRdX` is for writing, so the core must be the **only** holder afterwards: the X stands for exclusive (read with intent to modify). Every other copy is invalidated.

### BusRdX vs BusUpgr

- Both are for writing, and both invalidate the other copies.
- The difference is **whether the core already holds the data**. A core in I has nothing, so it sends `BusRdX` (fetch and invalidate). A core in S already has the data, so it sends `BusUpgr` (invalidate only, no data transfer).

### Which one is it?

1. Does my core already have the line (state M, E, or S)?
   - Reading: no request.
   - Writing in M or E: no request. Writing in S: `BusUpgr`.
2. Does my core not have the line (state I)?
   - Reading: `BusRd`.
   - Writing: `BusRdX`.

---

## MSI: Three States Per Copy

- Each cache keeps a state per line.
- The rule of thumb: **one writer or many readers**.

![[MSI.png]]

- **M (Modified)**
  - No other cache has a valid copy.
  - May differ from memory, as we can write to it.
  - Reads and writes allowed.
- **S (Shared)**
  - One of possibly many copies.
  - Matches memory, as we are only reading.
  - Reads only.
- **I (Invalid)**
  - No valid copy.
  - Don't use it for an access.

### How MSI Reacts

- When writing, we change our state to M. This can leave the main memory copy out of date, but because we notify the bus that the line is modified, we know the value is invalid at the other cores.
  - `BusUpgr` asks the others to invalidate their copies.
- Like in any cache, if the item is not in the cache we have a miss and must fetch it from main memory.
- When another core issues a read request, the cache holding the line in M must flush and then change its state to S.
  - The M-state core hears that someone wants to read, so it flushes to update main memory, letting the other core get the correct value, and downgrades to S.

### MSI as a State Machine

![[MSI as a state machine.png]]

#### State Changes: With and Without a Bus Request (MSI)

A state change only sends a bus request when the core needs data it does not have, or must tell other caches to drop their copies.

**Sends a bus request:**

| Change | Why | Request |
|---|---|---|
| I → S | read miss | `BusRd` |
| I → M | write miss | `BusRdX` |
| S → M | write hit; other caches may hold copies | `BusUpgr` |

**No bus request:**

| Change | Why |
|---|---|
| S → S, M → M | read hit, or write hit in M |
| M → S | another core reads (M also flushes its data) |
| M → I | another core writes (M also flushes its data) |
| S → I | another core writes or upgrades |

- MSI has no E state, so a read followed by a write always costs two requests (`BusRd`, then `BusUpgr`), even if nobody else has the line.

---

## MESI: An Exclusive State

- A common case: `x += 1` on data no other core is using. It reads `x`, then writes it.
- In MSI, that read-then-write sends two requests: `BusRd`, then `BusUpgr`.
- **E (Exclusive)**: no other cache has a valid copy, and it matches memory.
  - A read miss when no other cache has a valid copy gets E.
  - A write to E becomes M silently: no bus request.
  - Another core's read turns E into S.
- MESI reduces the traffic on the memory bus.
- E means no other cache has a copy, so there is no one to invalidate: a write in E only changes the cache's own state (E to M) and sets the dirty bit.

### MESI as a State Machine

![[Pasted image 20261203164646.png]]

#### Diagram Labels

- **Read hit (RH)**: the core already has the data (M, E, or S). No bus request.
- **Read miss**: the core does not have it (I). It sends `BusRd`.
  - **RMS**: another cache has it, so go to S.
  - **RME**: no other cache has it, so go to E.
- **Write hit (WH)**: the core already has the data, and what it does depends on the state:
  - State **M**: no bus request, stays M.
  - State **E**: no bus request, the state changes to M.
  - State **S**: send `BusUpgr` (tells the other caches to drop their copies), then the state changes to M.
- **Write miss (WM)**: the core does not have it. It sends `BusRdX` and goes to M.
- **Snoop hit on a read (SHR)**: another core reads a line I have. M flushes, then M and E go to S.
- **Snoop hit on a write (SHW)**: another core writes a line I have. My copy goes to I (M flushes first).

#### State Changes: With and Without a Bus Request (MESI)

**Sends a bus request:**

| Change | Why | Request |
|---|---|---|
| I → E | read miss, no other cache has it | `BusRd` |
| I → S | read miss, another cache has it | `BusRd` |
| I → M | write miss | `BusRdX` |
| S → M | write hit; other caches may hold copies | `BusUpgr` |

**No bus request:**

| Change | Why |
|---|---|
| E → M | write hit; no other cache has a copy, so nobody to tell |
| E → E, S → S, M → M | read hit, or write hit in M |
| E → S | another core reads |
| E → I | another core writes |
| M → S | another core reads (M also flushes its data) |
| M → I | another core writes (M also flushes its data) |
| S → I | another core writes or upgrades |

- The only difference from MSI is E: a read then a write costs one request (`BusRd`) instead of two.

---

## More States

![[More States.png]]

- **O (Owned)**, in MOESI: the owner keeps a modified line while others share it, and writes it back later. There is no write-back on every read by another core.
- **F (Forward)**, in MESIF: of the shared copies, one is chosen to answer requests, so several caches don't answer at once.

---

## Snooping Doesn't Scale

- Every request goes to every cache, and only one request is handled at a time.
- With many cores, the bus becomes the bottleneck.
- **Directory**: keep, for each block, which caches have it and in what state, and send messages only to those caches.
- Snooping and directories enforce the same states. They differ in who finds out: everyone, or only the caches the directory names.

### Snooping or Directory

| | Snooping | Directory |
|---|---|---|
| Hardware | Simpler | Extra storage |
| Latency | Fewer hops: lower latency | Extra hops |
| Who hears a request | Every cache | Only the caches the directory names |
| Scaling | Bus is the bottleneck | Scales to many cores; no shared bus to wait for |

- Real chips mix them: snooping inside a group of cores, plus **snoop filters** (a small directory) that skip caches known not to hold the block.

![[Read with directory.png]]

---

## Coherence Costs Time

- We can have **false sharing** (see [[Concurrency, Parallelism, and Rust/Threads and Cores/False Sharing|False Sharing]]).
- We can save some time with padding, but at the cost of space.

---

## Coherence Is Not Atomicity

- Coherence orders the writes to `x`. It doesn't make a read and a write one step: that needs an atomic read-modify-write or a lock (see [[Concurrency, Parallelism, and Rust/Implementing Threads/Implementing Threads#Atomic Read-Modify-Write Instructions|Atomic Read-Modify-Write Instructions]] and [[Concurrency, Parallelism, and Rust/Writing Multithreaded Code/Mutual Exclusion Locks|Mutual Exclusion Locks]]).

---

## Related

- [[Concurrency, Parallelism, and Rust/Threads and Cores/False Sharing|False Sharing]]: invalidation mechanics and cache line padding
- [[Concurrency, Parallelism, and Rust/Threads and Cores/Cache Topology and Scheduler Queues|Cache Topology and Scheduler Queues]]
- [[Concurrency, Parallelism, and Rust/Writing Multithreaded Code/Memory Reordering and Fences|Memory Reordering and Fences]]: consistency vs coherence
- [[Concurrency, Parallelism, and Rust/Memory Models/Store Buffers|Store Buffers]]: why a store can wait while a line is fetched with `BusRdX` or `BusUpgr`
- [[Datacenter Systems/Server Memory Systems/Memory Consistency and Cache Coherence|Memory Consistency and Cache Coherence]]
- [[Hardware & Software Interface/Cache/Cache Organization|Cache Organization]]

## Industry Standard Terms

- **Snooping** → bus-based (snoopy) coherence protocol
- **Directory** → directory-based coherence protocol
- **Flush** → write-back / cache-to-cache transfer
- **`BusRd` / `BusRdX` / `BusUpgr`** → read / read-for-ownership (RFO) / upgrade request
- **Snoop filter** → partial directory
- **MSI / MESI / MOESI / MESIF** → invalidation-based coherence protocols
- **Write propagation / write serialization** → the two coherence invariants

## Sources

- *A Primer on Memory Consistency and Cache Coherence* (2nd ed., 2020), ch. 6 to 8
- *What Every Programmer Should Know About Memory* (2007), section 3.3
