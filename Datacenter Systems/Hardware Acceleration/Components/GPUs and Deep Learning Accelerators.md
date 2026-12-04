# Hardware Acceleration: GPUs and Deep Learning Accelerators

## Deep Learning Workloads

Deep learning has two phases, and **both rely heavily on matrix operations** (activations flow through layers of weights):

- **Training**: prepare the model, i.e. find the weights.
- **Inference**: use the trained model on new inputs.

Applications: computer vision (image and facial recognition, medical image analysis), natural language processing (speech recognition, language generation with large language models), autonomous vehicles (object tracking, decision making), and recommendation systems (YouTube, e-commerce).

Datacenter infrastructure for deep learning therefore needs efficient hardware (GPUs and [[Datacenter Systems/Hardware Acceleration/Components/TPUs|TPUs]]), systems for parallelizing large applications, and high-performance networks and interconnects.

## Why Specialized Accelerators

- **Matrix operations are straightforward to implement in hardware**, and far more efficient there than on a CPU in both throughput and energy.
- **Parallelism**: hardware can perform many multiply-accumulates at once, and matrix operations parallelize easily. The individual multiply-accumulates are independent of one another, so **we do not care in what order they finish**; only the final results matter.
- **Memory**: running several models at once requires enough memory to hold them, and the design has to strike a balance between memory bandwidth and the amount of compute acceleration, because extra arithmetic units are useless if memory cannot feed them.

### Compute Demand

- **Training**: [[Datacenter Systems/Hardware Acceleration/Components/Moore's Law and Dennard Scaling|Moore's Law]] is not keeping up with the growth in training compute requirements (measured in PFLOPs, 1 PFLOP = 1 quadrillion floating point operations). Compute requirements grow with the number of weights, neurons, and layers in the models. Moore's Law is also slowing down, while the growth curve of large language models keeps rising, so the gap widens.
- **Inference**: in the early 2000s Google saw little benefit from specialized hardware. In 2013 it considered a future where 100 million people used voice search for 3 minutes a day (speech recognition DNNs) and estimated that this would **double its computation demand**, which would be very expensive on CPUs. This is what started the TPU.

---

## GPUs

### History

A **GPU** was originally designed to create images for display: video processors for arcade games (1970s), graphics processors for PCs (1980s), 3D rendering (1990s). In the 2000s GPUs became more programmable and were applied to general-purpose compute: linear algebra, scientific computing, processing packets, mining bitcoin.

### CPUs vs GPUs: Where the Transistors Go

| Rank (most to least) | CPU | GPU |
| :--- | :--- | :--- |
| 1 | Cache | Arithmetic logic units (ALUs) |
| 2 | Control optimization (branch prediction, out-of-order execution) | Registers |
| 3 | ALUs (the cores) | Cache |
| 4 | Registers | Control optimization |

A CPU spends its transistors making one thread fast (hiding memory latency with caches, speculating past branches). A GPU spends them on arithmetic and registers, and hides latency by having other threads to run.

**CPU**:

- Transistors are allocated to **caches, the TLB, and the MMU**.
- Single-threaded code tends to need to be aware of **locality**, so the cache is where the budget goes.
- The control logic is optimized for single-threaded code (branch prediction, out-of-order execution), which is the cost explained in [[Datacenter Systems/Hardware Acceleration/Components/CPU Overheads and Acceleration|CPU Overheads and Acceleration]].
- The amount of state held per thread is small (few registers).

**GPU**:

- Data has little locality, so instead of caching it we **stream the data through the ALUs**.
- Streaming needs **higher DRAM bandwidth** than a CPU, which is why a GPU can devote less area to cache.
- Some control optimization is still built in, because many threads sharing one program run into more complex shared-program and branching behavior (see the warp divergence note in the Deep Dive).

### Threading Models

- **CPU**: each thread executes its own instruction sequence; only tens or hundreds of threads run in parallel (1-2 per core).
- **GPU**: thousands of threads in parallel, which requires **SIMT** (Single-Instruction, Multiple Thread), similar to SIMD but with a thread per lane. Supporting that many threads needs a **wider register file**, since every thread keeps its own registers.

### SIMT

- A program is divided into **warps**; each warp holds multiple parallel threads (e.g., 32).
- A warp executes **one instruction at a time** (single instruction), but each thread has its **own register state**.
- A thread uses its **thread id** to find its position in the array, and that is how the work is parallelized without a loop.
- Because some threads can finish before others, SIMT code needs a **barrier** when later work depends on all threads having finished.

Vector addition shows the programming difference. On the CPU a loop visits every element:

```c
void VecAdd(float* A, float* B, float* C, int N) {
  for (int i = 0; i < N; i++)
    C[i] = A[i] + B[i];
}
```

On the GPU, the loop disappears: every thread handles one element, identified by its thread index (version 1):

```c
void VecAdd(float* A, float* B, float* C, int N) {
  i = thread_index;
  C[i] = A[i] + B[i];
}
```

Version 2 adds a bounds check, because threads are launched in whole warps, so there can be more threads than elements:

```c
void VecAdd(float* A, float* B, float* C, int N) {
  i = thread_index;
  if (i < N)
    C[i] = A[i] + B[i];
}
```

```mermaid
flowchart TD
    K[Kernel launch: VecAdd] --> W1[Warp 0: threads 0-31]
    K --> W2[Warp 1: threads 32-63]
    K --> W3[Warp n: ...]
    W1 -->|same instruction, different registers| E1[C 0..31 = A + B]
    W2 --> E2[C 32..63 = A + B]
```

---

## How the TPU Differs

The [[Datacenter Systems/Hardware Acceleration/Components/TPUs|TPU]] follows the same idea with a different transistor budget: it is **more parallel than a GPU** (65,536 multiply-accumulate units), it has **its own memory**, and it is better suited to machine learning because it is built around exactly the matrix operations above.

---

## Deep Dive

- Because a warp shares one instruction stream, threads in a warp that take different sides of an `if` cannot run simultaneously; the hardware runs each side with the other threads masked off (warp divergence). This is why the bounds check in version 2 is cheap but data-dependent branching in general is costly on GPUs.

---

## Industry Standard Terms

| Course term | Industry equivalent |
| :--- | :--- |
| SIMT / warp | NVIDIA CUDA execution model (warp = 32 threads); wavefront on AMD |
| thread_index | `threadIdx` / `blockIdx` computed global index in CUDA |

---

## Related
- [[Datacenter Systems/Hardware Acceleration/Hardware Acceleration|Hardware Acceleration]]
- [[Datacenter Systems/Hardware Acceleration/Components/TPUs|TPUs]]
- [[Datacenter Systems/Hardware Acceleration/Components/CPU Overheads and Acceleration|CPU Overheads and Acceleration]]
- [[Datacenter Systems/Hardware Acceleration/Components/Bitcoin and ASIC Clouds|Bitcoin and ASIC Clouds]] (GPUs as an intermediate step in Bitcoin mining)
