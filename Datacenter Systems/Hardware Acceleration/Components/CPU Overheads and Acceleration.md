# Hardware Acceleration: CPU Overheads and Acceleration

A general-purpose CPU is built so that **any program** runs reasonably fast. To do that it spends most of its transistors and energy on machinery that is not the computation itself (the add or the multiply). This note explains what each piece of that machinery does, why it is worth it for arbitrary code, and why it becomes pure overhead once the task is known, stable, and well understood. That second half is the opening that [[Datacenter Systems/Hardware Acceleration/Hardware Acceleration|hardware acceleration]] exploits.

---

## Is the Machinery Wasted?

The overhead items in the hub note are not useless. They are the reason a CPU is fast on arbitrary code: they **provide the speedup of a single instruction stream**. They are "overhead" only measured against the useful work, i.e. the arithmetic that produces the answer. The cost shows up as **energy and area per useful operation**, not as slow execution:

- A CPU core can be very fast at one thread, yet most of the energy of each instruction goes to fetching, decoding, tracking, and moving it, and only a small fraction goes to the ALU operation it requested.
- Every feature exists to handle something the hardware **does not know in advance**: which instructions are independent, which way a branch will go, where the next load will land, what data will be reused.
- For a fixed task like pattern matching packets or computing a hash, all of those unknowns are known at design time, so a dedicated circuit **does not need to rediscover them for every instruction, every time**.

The trade-off is therefore not "useful hardware vs useless hardware", but **generality (pay to discover everything at runtime) vs specialization (decide everything at design time)**.

```mermaid
flowchart LR
    subgraph CPU [CPU: one instruction]
        F[Fetch] --> D[Decode] --> R[Rename and track dependencies] --> S[Schedule out of order] --> X[ALU: the actual computation] --> M[Translate address and access caches] --> C[Commit in order]
    end
    subgraph ACC [Accelerator: same work]
        P[Wired pipeline stages] --> X2[ALU: the actual computation] --> B[Streaming buffer]
    end
```

## What Each CPU Mechanism Does and Why a Fixed Task Does Not Need It

### Instruction Decode

Every operation is encoded as an instruction that must be **fetched from memory, decoded, and broken into internal operations** before anything executes. This happens again for every dynamic instruction, even when a tight loop runs the same few instructions billions of times. In an accelerator the "program" is the wiring of the circuit, so there is no fetch and no decode.

### Out-of-Order Execution and Branch Prediction

To keep the ALUs busy while a slow load is outstanding, the CPU looks at a window of upcoming instructions and runs the independent ones early (see [[Concurrency, Parallelism, and Rust/Threads and Cores/SMT and Out-of-Order Execution|SMT and Out-of-Order Execution]]). It also **predicts** the direction of branches and keeps executing down the predicted path. If the guess is wrong, all the speculative work is thrown away and the pipeline restarts, so energy was spent for nothing. An accelerator whose dataflow is known up front lays out a pipeline in which every stage always has work, with no guessing.

### Data and Control Dependency Tracking

Out-of-order execution is only correct if the hardware knows which instructions depend on which results. Every instruction is checked against the instructions still in flight (read-after-write and other register hazards), registers are renamed, and results are committed in program order. This bookkeeping is a large, always-on structure. In a fixed dataflow design the dependencies are **wires between stages**, decided once at design time.

### Address Translation

Every load and store uses a virtual address that must be translated to a physical one through the TLB (and a page-table walk on a miss), supported by the MMU (see [[Hardware & Software Interface/Memory Management/Translation Lookaside Buffer (TLB 351)|Translation Lookaside Buffer]]). This is needed because many processes share memory with isolation. A streaming accelerator that reads one buffer front to back can translate once, or work directly on a buffer it owns.

### The Cache Hierarchy

Caches are large SRAM arrays with tags, associative lookups, and coherence logic (see [[Concurrency, Parallelism, and Rust/Memory Models/Cache Coherence|Cache Coherence]]). They bet that recently used data will be reused (see [[Hardware & Software Interface/Cache/Cache Locality|Cache Locality]]). That bet is excellent for general single-threaded code, but if the access pattern is **known** (stream the packet through once, or read a weight matrix in order), explicit buffers sized to the task do the same job with far less area and energy, and no tag checks.

### Summary

| CPU mechanism | Why a CPU needs it | What a fixed-function design does instead |
| :--- | :--- | :--- |
| Instruction fetch and decode | Program is unknown data in memory | Operation is hard-wired into the circuit |
| Out-of-order execution | Hide latency of unpredictable stalls | Pipeline laid out so stages stay busy |
| Branch prediction | Control flow depends on data | Control flow fixed or handled by parallel lanes |
| Dependency tracking and renaming | Independence is only visible at runtime | Dependencies are wires, fixed at design time |
| Address translation (TLB, MMU) | Isolation between many processes | Translate once, or use buffers the accelerator owns |
| Cache hierarchy | Guess at reuse for arbitrary access patterns | Explicit streaming buffers matching the known pattern |

This is the same accounting as the [[Datacenter Systems/Hardware Acceleration/Components/GPUs and Deep Learning Accelerators|CPU vs GPU transistor table]]: a CPU spends its budget on cache and control optimization to make one thread fast; a GPU or TPU spends it on arithmetic.

## The Software Half of the Overhead

Roughly **50% of CPU time in datacenters** is spent in the OS kernel and runtime libraries rather than in the application. Hardware cannot fix this part alone: the same idea has to be applied in software by **de-layering**, for example bypassing the kernel as in [[Datacenter Systems/Queuing Theory/Shenango|Shenango]], or by moving a stable, well-understood piece of that work (such as packet processing in [[Datacenter Systems/Hardware Acceleration/Components/FPGAs and AccelNet|AccelNet]]) into hardware.

---

## Deep Dive

Everything below goes beyond what was covered in class.

### Rough Energy Costs of Operations

Order-of-magnitude figures published for an older process node (about 45nm, from Mark Horowitz's ISSCC 2014 keynote) show why the arithmetic is the cheap part:

| Operation | Approximate energy |
| :--- | :--- |
| 32-bit integer add | about 0.1 pJ |
| 32-bit floating-point multiply | about 4 pJ |
| Read from a small (8 KB) on-chip cache | about 10 pJ |
| Read from DRAM | on the order of 1,000+ pJ |

Absolute values change with each process generation, but the **ratios** have stayed similar: moving a value costs far more than computing with it. An instruction that does a 0.1 pJ add but passes through fetch, decode, rename, schedule, and a cache access spends nearly all of its energy outside the ALU. This is the quantitative form of the "overhead" argument above, and it is why accelerators focus on reducing data movement (streaming buffers, local scratchpads, HBM) as much as adding multipliers.

### Dark Silicon

After [[Datacenter Systems/Hardware Acceleration/Components/Moore's Law and Dennard Scaling|Dennard scaling ended]], a chip can contain more transistors than it can power on at once within its thermal limit. The part that must stay off is called **dark silicon**. This turns specialization into a good use of area: a block that is dark most of the time costs only area, and when its task arrives it runs far more efficiently than the general cores would.

### Specialization Inside the CPU

CPUs themselves have absorbed accelerator ideas as instruction set extensions and on-die blocks, so the line between "CPU" and "specialized CPU" is blurry.

| Technique | Idea | Examples | Limitation |
| :--- | :--- | :--- | :--- |
| SIMD / vector instructions | One instruction operates on many data lanes (e.g., 512 bits = 16 `float32` values), so fetch, decode, and rename cost is amortized over many elements | SSE, AVX2, AVX-512, ARM NEON and SVE | Needs regular data-parallel code; wide units can lower clock speed or add power |
| Fused multiply-add (FMA) | Multiply and add in one instruction with one rounding, doubling arithmetic per instruction | FMA3 on x86, `fmla` on ARM | Only helps multiply-accumulate patterns |
| Low-precision dot products | Pack 8-bit or bfloat16 operands so one instruction performs many multiply-accumulates | AVX-512 VNNI, BF16 instructions (the same idea as the 8-bit [[Datacenter Systems/Hardware Acceleration/Components/TPUs\|TPU]] multipliers) | Needs models that tolerate low precision |
| Matrix tile extensions | Registers hold 2D tiles and one instruction multiplies tiles, bringing a small systolic-array-like unit into the core | Intel AMX, ARM SME | Narrow software support; far smaller than a dedicated TPU |
| Crypto, hash, and checksum instructions | Fixed algorithms get dedicated instructions | AES-NI, SHA extensions, `PCLMULQDQ`, CRC32 | Fixed to the standard algorithm; a CPU with SHA instructions is still far behind the ASIC rows in the [[Datacenter Systems/Hardware Acceleration/Components/Bitcoin and ASIC Clouds|Bitcoin and ASIC Clouds]] table |
| Heterogeneous cores | Mix big, fast cores with small, efficient cores on one chip | ARM big.LITTLE, Intel performance and efficiency cores | Scheduler must place work correctly |
| On-package accelerators | Fixed-function engines on the CPU package share memory with the cores and avoid PCIe hops | Intel Sapphire Rapids: QAT (crypto and compression), DSA (data movement), IAA (analytics), DLB (queue load balancing) | Specific to one CPU family; software must be changed to call them |

SIMD is the CPU's miniature version of the GPU idea in [[Datacenter Systems/Hardware Acceleration/Components/GPUs and Deep Learning Accelerators|GPUs and Deep Learning Accelerators]]: GPU SIMT gives each lane its own register state and thread identity, whereas SIMD lanes are explicit slots in one wide register that the programmer or compiler must pack.

### In-Core Instruction vs Offload Device

Where an accelerator sits determines how much of its speedup survives:

| Placement | Overhead per use | Good for |
| :--- | :--- | :--- |
| Instruction in the core (SIMD, AES-NI) | Almost none; data is already in registers and cache | Short operations on small data |
| On-package engine (QAT, DSA) | Descriptor submission, shared memory, no PCIe | Medium operations such as compression or bulk copies |
| PCIe device (GPU, TPU v1, FPGA card) | DMA transfer in and out, launch latency | Large batches where compute dominates transfer |
| Inline on the data path (bump-in-the-wire FPGA, SmartNIC) | None added; it sees every packet anyway | Per-packet streaming work |

A small task offloaded across PCIe can be **slower** than running it on the CPU, because transfer and launch time exceed the compute saved. This is part of why the FPGA table shows speedups below 1x for tasks like document filtering.

### Datacenter Tax Candidates

Work that appears in nearly every datacenter service and is stable enough to accelerate includes memory copies, compression, hashing and checksums, serialization of RPC messages, memory allocation, and networking and kernel work. These are good targets precisely because they are small, well-defined, and shared across many applications, which is the argument behind the on-package engines above and behind [[Datacenter Systems/Hardware Acceleration/Components/FPGAs and AccelNet|AccelNet]].

---

## Formal Analysis

### Formal Definition

Amdahl's Law bounds the overall speedup when a fraction $p$ of the runtime is accelerated by a factor $s$:

$$S_{overall} = \frac{1}{(1 - p) + \frac{p}{s}}$$

As $s \to \infty$, $S_{overall} \to \frac{1}{1 - p}$. See [[Data Structures and Parallelism/Parallelism/Amdahl's Law|Amdahl's Law]].

### Simplified Explanation

You can only speed up the part you replace. If half of datacenter CPU time is the kernel and libraries and you made that part infinitely fast, the whole system would at best run twice as fast. This is why real gains from an accelerator are "always smaller than advertised": the accelerated kernel may be 100x faster, but the code around it, the data movement to reach it, and the unaccelerated fraction are still on the CPU.

---

## Industry Standard Terms

| Course term | Industry equivalent |
| :--- | :--- |
| CPU overhead (decode, OoO, caches) | Control and data-movement overhead; "von Neumann bottleneck" |
| Specialized CPUs | Domain-specific architectures (DSAs) |
| De-layering | Kernel bypass, vertical integration, co-design |
| Fixed-function pipeline | Dedicated datapath / hardwired logic |
| Dark silicon | Power-limited (utilization wall) design |

---

## Related
- [[Datacenter Systems/Hardware Acceleration/Hardware Acceleration|Hardware Acceleration]]
- [[Datacenter Systems/Hardware Acceleration/Components/Moore's Law and Dennard Scaling|Moore's Law and Dennard Scaling]]
- [[Datacenter Systems/Hardware Acceleration/Components/GPUs and Deep Learning Accelerators|GPUs and Deep Learning Accelerators]]
- [[Concurrency, Parallelism, and Rust/Threads and Cores/SMT and Out-of-Order Execution|SMT and Out-of-Order Execution]]
- [[Datacenter Systems/Queuing Theory/Shenango|Shenango]]
