# Concurrency, Parallelism, and Rust: Profiling, Memory Layout, and GPUs

This note covers what to do *before* and *around* writing fast code. It starts with **profiling and benchmarking** (measure first, on the real machine, here the `attu` servers), then why **memory access patterns** on a CPU decide performance, then how a **CPU** and a **GPU** spend their hardware differently, how **SIMT** and the **warp** execute one instruction across many threads, how **matrix multiplication** is restructured into blocks to suit a GPU, and ends with a **performance checklist**. It builds on [[Concurrency, Parallelism, and Rust/Scaling and Async/SIMD and Data Parallelism|SIMD and Data Parallelism]], which introduced SIMD and sketched GPUs.

---

## Profiling, Benchmarking, and Memory Layout

All measurements in this section were taken on `attu`, the course's shared Linux machines.

### Profile Before You Optimize

Guessing where a program is slow is usually wrong, so we **profile before we optimize**.

- **`callgrind`** runs the program under a simulator and counts instructions per function and per line. It **needs no root**, so it works on shared machines like `attu`.
- It tells us **where** we can optimize: which functions and lines dominate the cost.

```bash
# run under callgrind (slow, but exact instruction counts)
valgrind --tool=callgrind ./target/release/my_program input.txt

# read the report: functions sorted by instructions executed
callgrind_annotate callgrind.out.<pid>
```

### Microbenchmark, Version Control, and Tests

Profiling finds the hot spot; a **microbenchmark** tells us whether a change helped. Combine three tools:

| Tool | What it gives us |
|---|---|
| **Microbenchmark** | The time of the hot code, before and after |
| **Version control** | A known-good version to compare against and return to |
| **Test suite** | Proof the optimized code still gives the right answer |

The loop is: change one thing, run the tests (they must still pass), run the microbenchmark (are we **faster or slower**?), and commit or revert.

```mermaid
flowchart LR
    A[Profile with callgrind] --> B[Pick the hot spot]
    B --> C[Change one thing]
    C --> D{Tests still pass?}
    D -->|no| E[Revert via version control]
    D -->|yes| F{Faster in microbenchmark?}
    F -->|no| E
    F -->|yes| G[Commit]
    E --> B
    G --> A
```

---

## Memory Access Patterns on the CPU

A CPU reads memory in **64-byte cache lines**, not single bytes. When a loop reads **consecutive addresses**, the hardware **prefetches the next cache line** before the loop asks for it, so most loads hit the cache. Random jumps defeat the prefetcher and each load can pay a full memory latency.

- Keep **cache locality** in mind: use all the bytes in each line you fetch, and touch them in an order the hardware can predict. See [[Hardware & Software Interface/Cache/Cache Locality|Cache Locality]] and [[Hardware & Software Interface/Cache/Spatial Locality|Spatial Locality]].
- **Lay data out optimally.** It can be cheaper to keep **redundant copies** of the data, each laid out for a different query, than to serve every query from one layout.
- We want to **avoid cache misses**, and `cachegrind` (from the same Valgrind family as `callgrind`) shows where they happen.

```rust
// Row-major 2D array: m[row][col] is stored row after row.
let n = 4096;
let m = vec![vec![1u32; n]; n];

// Good: inner loop walks consecutive addresses (prefetcher friendly).
let mut sum = 0u64;
for row in 0..n {
    for col in 0..n {
        sum += m[row][col] as u64;
    }
}

// Bad: inner loop jumps a whole row (4096 * 4 bytes) each step,
// so almost every access lands on a different cache line.
let mut sum = 0u64;
for col in 0..n {
    for row in 0..n {
        sum += m[row][col] as u64;
    }
}
```

Both loops do identical arithmetic; only the access order differs, and the second is typically several times slower. A related hazard when several threads write neighbouring data is [[Concurrency, Parallelism, and Rust/Threads and Cores/False Sharing|False Sharing]].

```bash
# count cache misses per line of source
valgrind --tool=cachegrind ./target/release/my_program input.txt
cg_annotate cachegrind.out.<pid>
```

---

## CPU vs GPU

The two chips spend their transistors on opposite goals.

| | CPU core | GPU |
|---|---|---|
| Goal | Make **one thread** fast | Run **many threads** at once |
| Hardware spent on | Large caches, branch prediction, out-of-order execution | Many simple arithmetic units |
| Caches | Large | Small |
| Threads per core | Few | Many |

- A CPU core hides latency with machinery: caches avoid memory waits, branch prediction avoids pipeline stalls, and [[Concurrency, Parallelism, and Rust/Threads and Cores/SMT and Out-of-Order Execution|out-of-order execution]] finds other work to do while waiting.
- A GPU hides latency with **more threads**: when one stalls, another runs. That only pays off when there is enough independent work to fill thousands of simple units.

---

## SIMT: Single Instruction, Multiple Threads

On a CPU, SIMD is **explicit**: one thread issues a vector instruction that operates on lanes. On a GPU, SIMT is **per thread**: we write the code for **one element**, and every thread runs it on its own index.

```rust
// CPU (SIMD): one thread, one instruction over 32 byte-lanes
let x = _mm256_loadu_si256(...);
let eq = _mm256_cmpeq_epi8(x, y);

// GPU (SIMT): this code runs once per thread, where i is the thread's index
c[i] = a[i] + b[i];
```

The CPU line says "compare 32 lanes". The GPU line says "I am thread `i`; add my element." Together the threads cover the whole array.

### Warps

The GPU groups **32 threads into a warp** and **issues each instruction to the whole warp** at once. The warp is the unit the hardware schedules; its 32 threads move in lockstep, which is the same shape as a 32-lane SIMD instruction with a thread per lane. See [[Concurrency, Parallelism, and Rust/Scaling and Async/SIMD and Data Parallelism#GPUs: SIMD on Steroids|GPUs: SIMD on Steroids]].

```mermaid
flowchart TD
    I[One instruction: c i = a i + b i] --> W
    subgraph W [Warp of 32 threads]
        direction LR
        T0[thread 0: i=0]
        T1[thread 1: i=1]
        T2[thread 2: i=2]
        T31[thread 31: i=31]
    end
```

---

## Matrix Multiplication

Matrix multiplication shows why we must **know how to decompose the problem and move the memory around**, not just parallelize the arithmetic.

- The naive approach computes the output **line by line** (one row of results at a time), streaming whole rows and columns from memory repeatedly.
- On a GPU we instead compute **blocks (chunks)**: each group of threads owns one small tile of the output, loads the tiles of the inputs it needs once, and reuses them for many multiplies before moving on. This turns repeated far-away reads into reuse of nearby data.

```rust
// Blocked (tiled) matrix multiply: C += A * B for n x n row-major matrices.
// Each BLOCK x BLOCK tile of A, B, and C is small enough to stay in cache.
const BLOCK: usize = 32;

fn matmul_blocked(a: &[f32], b: &[f32], c: &mut [f32], n: usize) {
    for ii in (0..n).step_by(BLOCK) {
        for jj in (0..n).step_by(BLOCK) {
            for kk in (0..n).step_by(BLOCK) {
                // work on one tile triple
                for i in ii..(ii + BLOCK).min(n) {
                    for k in kk..(kk + BLOCK).min(n) {
                        let aik = a[i * n + k];
                        for j in jj..(jj + BLOCK).min(n) {
                            c[i * n + j] += aik * b[k * n + j];
                        }
                    }
                }
            }
        }
    }
}
```

The innermost loop walks `b` and `c` along a row (consecutive addresses), and each tile is reused `BLOCK` times before being evicted. On a GPU the same decomposition maps one tile to one group of threads.

---

## Performance Checklist

| Area | Question to ask |
|---|---|
| **Work** | Is the independent work divided so the workers **finish at about the same time**? |
| **Memory** | Do we **use every byte** each cache line brings, in an order the hardware can predict? |
| **Sharing** | Is there **lock contention**, or are **cache lines moving between cores**? |
| **Serial parts** | [[Concurrency, Parallelism, and Rust/Decomposition/Scaling Laws|Amdahl's law]] bounds the speedup: how much of the program is still serial? |
| **Measurement** | Did we **time the whole job**, **repeat the runs**, and **check the answer**? |

---

## Deep Dive

Material beyond what was covered in class. Most of it fills in how a GPU is actually organized and programmed.

### GPU Execution Hierarchy

SIMT code is launched as a **grid** of **thread blocks**, and each block is split into warps:

| Level | What it is | Size (NVIDIA) | Can threads synchronize? |
|---|---|---|---|
| **Thread** | One instance of the kernel, with its own index | 1 | n/a |
| **Warp** | The group the hardware issues one instruction to | 32 threads | Implicitly (lockstep) |
| **Thread block** | A group scheduled onto one **streaming multiprocessor (SM)**; shares fast memory | Up to 1024 threads | Yes (barrier) |
| **Grid** | All blocks of one kernel launch | Thousands to millions of threads | No (only between launches) |

```mermaid
flowchart TD
    G[Grid: one kernel launch] --> B0[Block 0]
    G --> B1[Block 1]
    G --> BN[Block N]
    B0 --> W0[Warp 0: threads 0-31]
    B0 --> W1[Warp 1: threads 32-63]
    B1 --> W2[Warp 0: threads 0-31]
    B0 -.->|runs on| SM[One streaming multiprocessor]
```

A thread computes its global index from where it sits in this hierarchy. That is the `i` in `c[i] = a[i] + b[i]`:

```cuda
// CUDA kernel: runs once per thread.
__global__ void vec_add(const float* a, const float* b, float* c, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;  // my global index
    if (i < n) {                                    // guard: grid may overshoot n
        c[i] = a[i] + b[i];
    }
}

// Host code: launch enough 256-thread blocks to cover n elements.
int threads = 256;
int blocks  = (n + threads - 1) / threads;          // ceiling division
vec_add<<<blocks, threads>>>(d_a, d_b, d_c, n);
```

Blocks are independent, so the hardware can run them in **any order on any SM**. That independence is what lets the same program scale from a small GPU to a huge one.

### Memory Hierarchy

A GPU has distinct memory spaces, and where data lives decides performance:

| Memory | Scope | Speed | Notes |
|---|---|---|---|
| **Registers** | One thread | Fastest | Many thousands per SM; running out limits how many threads fit |
| **Shared memory** | One block | Very fast (on-chip) | Explicitly managed scratchpad; used for tiling |
| **L1 / L2 cache** | SM / whole chip | Fast | Small relative to the thread count |
| **Global memory** | All threads | Slow (hundreds of cycles) | The big off-chip memory; where inputs and outputs live |

- **Coalescing.** When the 32 threads of a warp read 32 **consecutive** addresses, the hardware merges them into a few wide memory transactions. If they read scattered addresses, it needs many. This is the GPU form of the CPU rule "use every byte of the cache line".
- **Tiling with shared memory.** The blocked matrix multiply above maps directly: a block loads one tile of `A` and `B` into shared memory, synchronizes, computes from the fast copy, then moves to the next tile.

```cuda
__global__ void matmul_tiled(const float* A, const float* B, float* C, int n) {
    __shared__ float As[TILE][TILE];
    __shared__ float Bs[TILE][TILE];

    int row = blockIdx.y * TILE + threadIdx.y;
    int col = blockIdx.x * TILE + threadIdx.x;
    float acc = 0.0f;

    for (int t = 0; t < n / TILE; ++t) {
        // each thread loads ONE element of each tile (coalesced along x)
        As[threadIdx.y][threadIdx.x] = A[row * n + t * TILE + threadIdx.x];
        Bs[threadIdx.y][threadIdx.x] = B[(t * TILE + threadIdx.y) * n + col];
        __syncthreads();                      // wait until the whole tile is loaded

        for (int k = 0; k < TILE; ++k)        // reuse the tile TILE times
            acc += As[threadIdx.y][k] * Bs[k][threadIdx.x];
        __syncthreads();                      // finish before overwriting the tile
    }
    C[row * n + col] = acc;
}
```

Each element fetched from slow global memory is used `TILE` times from fast shared memory, cutting global traffic by a factor of `TILE`.

### Hiding Latency With Occupancy

A CPU hides a slow load with caches and out-of-order execution. A GPU hides it by **switching warps**: when a warp waits on memory, the scheduler issues instructions from another **resident** warp, at no switching cost because every warp's registers stay on chip.

- **Occupancy** is the fraction of an SM's warp slots that are filled. Higher occupancy means more other warps to hide behind.
- It is limited by **registers per thread** and **shared memory per block**: a kernel that uses too many of either fits fewer blocks per SM.
- This is why a GPU needs **far more threads than cores**, and why small problems do not benefit.

### Warp Divergence

If threads in one warp take different sides of an `if`, the warp runs **both paths one after the other**, with the threads not on the current path masked off. This is the GPU form of the lane masks in [[Concurrency, Parallelism, and Rust/Scaling and Async/SIMD and Data Parallelism|SIMD]].

```cuda
// Divergent: even and odd threads in the same warp take different paths,
// so the warp executes BOTH branches back to back.
if (threadIdx.x % 2 == 0) { do_a(); } else { do_b(); }

// Not divergent: the condition is the same for all 32 threads in a warp.
if ((threadIdx.x / 32) % 2 == 0) { do_a(); } else { do_b(); }
```

### Host and Device Transfers

The GPU has its own memory, so a typical program has three steps: **copy inputs to the device, launch the kernel, copy results back**. Copies cross PCIe, which is far slower than GPU memory.

```mermaid
flowchart LR
    H[Host CPU memory] -->|copy in over PCIe| D[Device GPU memory]
    D --> K[Kernel runs on SMs]
    K --> D
    D -->|copy out over PCIe| H
```

- **Measure the whole job**, including the copies (the checklist's "time the whole job"). A kernel that is 50x faster but dominated by transfer time may lose to the CPU.
- Kernel launches are **asynchronous**: the CPU can queue work and do something else until it synchronizes.

### When a GPU Wins

| Good fit | Poor fit |
|---|---|
| Same operation over a huge array (vector math, matrix multiply, image filters) | Small inputs, where copying and launch cost dominate |
| Regular, predictable memory access | Pointer chasing and irregular access |
| Little branching, or branches uniform per warp | Heavily divergent branching |
| High arithmetic per byte moved | Mostly serial dependencies (see Amdahl's law in the checklist) |

### Other Notes

- **Why 32?** NVIDIA warps are 32 threads wide; AMD wavefronts are 32 or 64 depending on the generation.
- **Caches.** GPUs do have caches, just small relative to the number of threads; the class description "small caches" is the accurate one.
- **Rust and GPUs.** Kernels are usually written in CUDA C++ or a shading language and driven from Rust through bindings (for example `cudarc` or `wgpu`).

---

## Industry Standard Terms

| Course term | Industry equivalent |
|---|---|
| Blocks / chunks | Tiling / blocking / loop tiling |
| Warp | Warp (NVIDIA) / wavefront (AMD) |
| Thread block | Thread block (CUDA) / workgroup (OpenCL, Vulkan, WebGPU) |
| Shared memory | Shared memory (CUDA) / local data share (AMD) / workgroup memory |
| Streaming multiprocessor | SM (NVIDIA) / compute unit (AMD) |
| SIMT | Single Instruction, Multiple Threads (CUDA execution model) |
| Redundant copies per query | Denormalization / data layout per access pattern (row store vs column store) |
| Microbench | Microbenchmark (e.g. Criterion in Rust) |
| `callgrind` / `cachegrind` | Instruction-count and cache-simulation profilers (Valgrind tools) |

---

## Related

- [[Concurrency, Parallelism, and Rust/Scaling and Async/SIMD and Data Parallelism|SIMD and Data Parallelism]]: SIMD lanes, auto-vectorization, and the first look at GPUs
- [[Concurrency, Parallelism, and Rust/Threads and Cores/False Sharing|False Sharing]]: cache lines moving between cores
- [[Concurrency, Parallelism, and Rust/Memory Models/Cache Coherence|Cache Coherence]]: why shared lines bounce
- [[Concurrency, Parallelism, and Rust/Decomposition/Scaling Laws|Scaling Laws]]: Amdahl's and Gustafson's laws
- [[Concurrency, Parallelism, and Rust/Decomposition/Dynamic Allocation and Granularity|Dynamic Allocation and Granularity]]: dividing work so workers finish together
- [[Hardware & Software Interface/Cache/Program Optimizations via Cache|Program Optimizations via Cache]]: cache-aware loop restructuring
