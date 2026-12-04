# Hardware Acceleration: TPUs

A **Tensor Processing Unit (TPU)** is Google's custom ASIC for deep learning, built around [[Datacenter Systems/Hardware Acceleration/Components/GPUs and Deep Learning Accelerators|matrix operations]] at limited precision.

## Origin

- **2013**: concern about the CPU cycles that inference would need (see the voice search estimate).
- Google started designing a custom ASIC for inference, and **designed, verified, built, and deployed the TPU within 15 months**.
- **2015**: used internally at Google. **2016**: announced publicly.

---

## TPU v1: Inference Only

- A **coprocessor connected via PCIe**, similar to a GPU. Only supports inference.
- Highly parallel: **65,536 multiply-accumulate units**, about 25x as many as a GPU and 400x as many as a CPU.
- Compared with a GPU it spends its transistor budget differently: more parallel, with its own memory, and better suited to ML (see [[Datacenter Systems/Hardware Acceleration/Components/GPUs and Deep Learning Accelerators#CPUs vs GPUs: Where the Transistors Go|CPUs vs GPUs: Where the Transistors Go]]).
- **One loop computes one layer**: the chip alternates between compute and storage as input flows through, producing results.
- **Low precision is sufficient** for inference: 8-bit multiplication. Smaller multipliers are much cheaper in area and energy, which is how so many fit on one chip.

```mermaid
flowchart LR
    H[Host CPU] -->|PCIe: input| T
    subgraph T [TPU v1]
        S[Storage] -->|operands| M[65,536 MAC units]
        M -->|layer output| S
    end
    T -->|PCIe: results| H
```

---

## Why Training Is Harder Than Inference

| Aspect | Why training is harder |
| :--- | :--- |
| Parallelism | Each inference is independent, but training must **converge on one set of weights** |
| Computation | Backpropagation requires derivatives and transposing matrices |
| Precision | Training requires higher precision than inference |
| Memory | Must store intermediate values from forward and backward passes |
| Programmability | Training algorithms evolve more than inference, so the hardware must be programmable |

---

## TPU v2: Inference and Training

Changes relative to v1:

- **Supports training.**
- **More flexible storage**: Activation Storage and Accumulators are combined into a shared **Vector Memory**.
- **More flexible activations**: the Activation Pipeline becomes a **Vector Unit**.
- **Memory**: the chip must both read and write intermediate values, so it uses higher-bandwidth memory (**HBM**).
- **Interconnect**: TPUs connect directly to other TPUs, forming **pods**, so one training job can span many chips.

---

## Lessons Learned from Several Years of TPUs

- **Design for the future**: 1 year to design, 1 year to deploy, 3 years in service. Models grow by a factor of 8 in 3 years, and models can change: transformers appeared in 2018 and 2 years later were 28% of the workload.
- **Cross-layer optimization** across hardware, compiler, and application.
- **Multi-tenancy support**: the chip must switch between models (multiple languages, experimental models), which needs a lot of DRAM. Running multiple models in parallel needs memory to hold all of them.
- **Memory is the main limiter of performance**: chips are limited by memory, and accessing memory is expensive. The design must balance **memory bandwidth against the amount of compute acceleration**, since more multiply-accumulate units do nothing if memory cannot feed them.
- **Optimize performance per total cost of ownership (TCO)**, where TCO = capital expenditure (CapEx) + operating expenditure (OpEx).

### Formal Definition
$$TCO = CapEx + OpEx$$

### Simplified Explanation
What matters is not the sticker price of the chip, but the price of buying it plus the electricity, cooling, and space it costs over its service life.

---

## Industry Standard Terms

| Course term | Industry equivalent |
| :--- | :--- |
| Vector Memory | Unified on-chip scratchpad |
| Pod | Multi-chip accelerator cluster / scale-up domain |
| HBM | High Bandwidth Memory |
| Performance per TCO | Cost efficiency (e.g., tokens or FLOPs per dollar) |

---

## Related
- [[Datacenter Systems/Hardware Acceleration/Hardware Acceleration|Hardware Acceleration]]
- [[Datacenter Systems/Computing Building Blocks/Computing Building Blocks|Computing Building Blocks]]
