# Datacenter Systems: Hardware Acceleration

**Hardware Acceleration** is the use of hardware specialized for a particular task, instead of a general-purpose CPU running layers of software, to get more computation per dollar and per watt. It matters in datacenters because the free scaling that made general-purpose CPUs cheaper every year has ended (see [[Datacenter Systems/Hardware Acceleration/Components/Moore's Law and Dennard Scaling|Moore's Law and Dennard Scaling]]).

---

## Why General-Purpose Hardware and Software Are Inefficient

Modern CPUs spend most of their transistors and energy on machinery that is not the computation itself:

- Instruction decode
- Out-of-order execution and branch prediction
- Data and control dependency tracking
- Address translation
- The cache hierarchy

These features are what make a CPU fast on arbitrary code, so they are not useless; they are inefficient **per unit of useful work**. Each exists to discover at runtime something the hardware cannot know in advance (which instructions are independent, which way a branch goes, which data will be reused), and most of the energy per instruction goes to that discovery rather than to the arithmetic. For a fixed, well-understood task none of those unknowns exist, so a dedicated circuit avoids paying for them. The mechanism behind each item is worked through in [[Datacenter Systems/Hardware Acceleration/Components/CPU Overheads and Acceleration|CPU Overheads and Acceleration]].

The software on top is inefficient too: roughly **50% of CPU time in datacenters** is spent in the OS kernel and runtime libraries rather than in the application. Acceleration attacks both problems by moving a well-understood, stable task into hardware that does only that task.

## Acceleration Options

The options form a spectrum from flexible-but-less-efficient to rigid-but-most-efficient:

```mermaid
flowchart LR
    CPU[General-purpose CPU] -->|more specialized| SCPU[Specialized CPUs]
    SCPU -->|more specialized| FPGA[FPGAs]
    FPGA -->|more specialized| ASIC[ASICs]
    SCPU -.- E1[GPU, TPU, SmartNIC, match/action switch]
    FPGA -.- E2[Catapult, AccelNet, high speed trading]
    ASIC -.- E3[ASIC Clouds]
```

| Option | What it is | Examples | Covered in |
| :--- | :--- | :--- | :--- |
| Specialized CPUs | Processors redesigned around one workload shape | GPUs (graphics, ML), TPUs (limited-precision matrix operations for ML), SmartNICs with embedded CPUs (packet processing), programmable match/action logic in switches | [[Datacenter Systems/Hardware Acceleration/Components/GPUs and Deep Learning Accelerators\|GPUs and Deep Learning Accelerators]], [[Datacenter Systems/Hardware Acceleration/Components/TPUs\|TPUs]] |
| FPGAs | Reprogrammable logic: the circuit itself can be rewritten | Catapult, AccelNet, high speed trading | [[Datacenter Systems/Hardware Acceleration/Components/FPGAs and AccelNet\|FPGAs and AccelNet]] |
| ASICs | Application-specific algorithm fixed in silicon | ASIC Clouds | [[Datacenter Systems/Hardware Acceleration/Components/Bitcoin and ASIC Clouds\|Bitcoin and ASIC Clouds]] |

The trade-off is flexibility against efficiency: the more of the algorithm is frozen into the circuit, the less energy and area is wasted on generality, but the more the design risks becoming obsolete if the workload changes.

## Topics

- [[Datacenter Systems/Hardware Acceleration/Components/Moore's Law and Dennard Scaling|Moore's Law and Dennard Scaling]]: why efficiency now matters more than it used to, and why acceleration is a software problem.
- [[Datacenter Systems/Hardware Acceleration/Components/CPU Overheads and Acceleration|CPU Overheads and Acceleration]]: what each piece of CPU machinery does, why a fixed task does not need it, and how CPUs absorb accelerator ideas (SIMD, crypto instructions, on-package engines).
- [[Datacenter Systems/Hardware Acceleration/Components/FPGAs and AccelNet|FPGAs and AccelNet]]: FPGA efficiency numbers, Pigasus, and Azure's SDN offload.
- [[Datacenter Systems/Hardware Acceleration/Components/GPUs and Deep Learning Accelerators|GPUs and Deep Learning Accelerators]]: training vs inference, why GPUs fit, SIMT.
- [[Datacenter Systems/Hardware Acceleration/Components/TPUs|TPUs]]: TPU v1 (inference), v2 (training), and lessons learned.
- [[Datacenter Systems/Hardware Acceleration/Components/Bitcoin and ASIC Clouds|Bitcoin and ASIC Clouds]]: proof of work and why it drove hardware from CPU to ASIC.

---

## Industry Standard Terms

| Course term | Industry equivalent |
| :--- | :--- |
| Specialized CPUs | Domain-specific architectures (DSAs) |
| ASIC Cloud | Fixed-function accelerator fleet / custom silicon deployment |
| Match/action logic in switches | Programmable data plane (e.g., P4 switches) |
| SmartNIC | Data Processing Unit (DPU) / Infrastructure Processing Unit (IPU) |

---

## Related
- [[Datacenter Systems/Computing Building Blocks/Computing Building Blocks|Computing Building Blocks]]: accelerator scaling (TPU vs video coding) in the context of scale-up and scale-out.
- [[Datacenter Systems/Datacenter Networking/Network Interface Cards|Network Interface Cards]]: Smart NICs.
- [[Datacenter Systems/Software Defined Networks|Software Defined Networks]]: programmable data planes.
