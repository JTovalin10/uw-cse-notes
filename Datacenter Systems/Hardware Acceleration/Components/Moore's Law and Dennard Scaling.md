# Hardware Acceleration: Moore's Law and Dennard Scaling

## The Two Laws

- **Moore's Law**: transistor density doubles every two years.
  - 1970-2010: doubled every two years.
  - 2010 onward: the rate of improvement is slowing.
- **Dennard scaling**: increases in transistor density are paired with improvements in power density.
  - 1970-2005: denser chips meant faster clock cycles, yet power consumption per unit area stayed constant, so each generation delivered more **compute per watt**.
  - 2005 onward: denser, faster chips consume more energy. Power density can no longer be held constant, so clock speeds stopped climbing.

Moore's Law gave **compute per area** and **compute per dollar**. Dennard scaling gave **compute per watt**. Together they outran application demand for decades; after 2005 (Dennard) and 2010 (Moore) the curves flatten while application demand, plotted on a log scale, keeps rising. Application demand is now exceeding what Moore's Law and Dennard scaling deliver.

### Why Dennard Scaling Worked

Dennard scaling let us do **more work with the same amount of power going into the chip**:

- We did not have to put in more power because smaller transistors consume less energy per transistor.
- The distance the electrons travel within the wires is shorter, so the **clock can run faster at the same power**.

So shrinking the chip paid for itself twice: more transistors in the same area, and each one switching faster without raising the power density. When this stopped, a denser and faster chip simply burned more energy.

```mermaid
flowchart TD
    A[1975-2005: Moore + Dennard] -->|compute/$ and compute/watt both improve| B[Hardware outpaces application demand]
    B --> C[2005: Dennard scaling ends]
    C -->|denser and faster chips use more energy| D[Clock speeds plateau]
    D --> E[2010+: Moore's Law slows]
    E -->|compute/$ no longer improves automatically| F[Efficiency becomes the lever: acceleration]
```

## Consequences When Density Grows Rapidly

- The cost of computing decreases over time without any effort.
- The cost of inefficiency and abstraction diminishes quickly: a slow layer of software is erased by the next hardware generation.
- New applications become cost-effective that were not possible before.

## Consequences When Density Grows Slowly or Stops

- The cost of computing does not decrease automatically.
- Computing **efficiency** becomes increasingly important.
- Efficiency improvements stay useful over a longer time horizon, because the next generation of hardware will not absorb them.
- New applications arrive only via **de-layering** (removing software abstraction layers) and better algorithms. This is the argument behind [[Datacenter Systems/Hardware Acceleration/Hardware Acceleration|hardware acceleration]], and also behind kernel-bypass work such as [[Datacenter Systems/Queuing Theory/Shenango|Shenango]].
- Since general-purpose CPUs are slowing down in speedup, we can instead build **more specialized CPUs**, such as GPUs (see [[Datacenter Systems/Hardware Acceleration/Components/GPUs and Deep Learning Accelerators|GPUs and Deep Learning Accelerators]]) and the other options on the [[Datacenter Systems/Hardware Acceleration/Hardware Acceleration#Acceleration Options|acceleration spectrum]]. The CPU overhead they remove is explained in [[Datacenter Systems/Hardware Acceleration/Components/CPU Overheads and Acceleration|CPU Overheads and Acceleration]].

## Cautions About Acceleration

### Efficiency Does Not Reduce Total Resource Consumption

Reducing resource consumption by making something more efficient usually does not make total consumption go down. The savings are absorbed because we find new applications with new capabilities that the improvement makes affordable, so overall resource consumption does not fall.

### Hardware Acceleration Is Really a Software Problem

Hardware acceleration is never only about hardware: using it requires **changing the code** to restructure the work so the accelerator can run it (for example the loop-to-threads rewrite in [[Datacenter Systems/Hardware Acceleration/Components/GPUs and Deep Learning Accelerators#SIMT|SIMT]], or AccelNet's first-packet flow setup).

### The Real Gap Is Smaller Than Advertised

The gap between a hardware accelerator and well-tuned software running on the CPU is always smaller than advertised. Headline speedups usually compare against an unoptimized CPU baseline and ignore the cost of data movement and the part of the program that is not accelerated (see the Amdahl analysis in [[Datacenter Systems/Hardware Acceleration/Components/CPU Overheads and Acceleration#Formal Analysis|CPU Overheads and Acceleration]]).

---

## Deep Dive

- **Why Dennard scaling ended**: shrinking transistors also means shrinking the supply voltage $V$ in proportion. Below a certain voltage, a transistor's **leakage current** grows (the threshold voltage cannot be lowered much without it), so $V$ stopped scaling around 2005 while the transistor count kept growing. With $V$ fixed, packing more transistors and clocking them faster raises power density, which is the "power wall" that ended clock speed growth.
- **Multicore as the response**: after 2005 the extra transistors went into more cores rather than faster ones, which shifts the burden to software parallelism (see the course on [[Concurrency, Parallelism, and Rust/Index|Concurrency, Parallelism, and Rust]]). Acceleration is the next step once even adding general cores no longer improves efficiency.
- The "efficiency gains get absorbed by new applications" observation is a version of the **Jevons paradox** from economics.

---

## Formal Analysis

### Formal Definition

Dynamic power of switching logic is

$$P \approx \alpha C V^{2} f$$

with activity factor $\alpha$, capacitance $C$, supply voltage $V$, and clock frequency $f$. Under classic Dennard scaling, shrinking all linear dimensions by a factor $\kappa$ gives $C \to C/\kappa$, $V \to V/\kappa$, $f \to \kappa f$, and area $\to$ area$/\kappa^{2}$. Power per transistor then falls by $1/\kappa^{2}$, exactly cancelling the $\kappa^{2}$ more transistors per area:

$$\frac{P}{\text{area}} = \text{constant}$$

### Simplified Explanation

Every generation, chips got smaller, faster, and cooler per transistor all at once, so you could put in more transistors and run them faster without the chip getting hotter. Once the voltage could no longer shrink, that free lunch ended.

---

## Industry Standard Terms

| Course term | Industry equivalent |
| :--- | :--- |
| Compute/watt | Performance per watt / energy efficiency |
| De-layering | Kernel bypass, vertical integration, co-design |
| Dennard scaling ends | Power wall |
| Specialized CPUs | Domain-specific architectures (DSAs) |

---

## Related
- [[Datacenter Systems/Hardware Acceleration/Hardware Acceleration|Hardware Acceleration]]
- [[Datacenter Systems/Hardware Acceleration/Components/CPU Overheads and Acceleration|CPU Overheads and Acceleration]]
- [[Datacenter Systems/Computing Building Blocks/Computing Building Blocks|Computing Building Blocks]]
