# Hardware Acceleration: FPGAs and AccelNet

An **FPGA** (Field-Programmable Gate Array) is reprogrammable logic: instead of executing instructions, the chip is configured into a circuit that implements the algorithm directly. This avoids CPU overheads (decode, out-of-order machinery, address translation, caches) while staying rewritable, unlike an ASIC. Examples in the course: Catapult, AccelNet, and high speed trading.

---

## How Much Does an FPGA Help?

Reported energy efficiency and speedup of FPGA vs CPU varies enormously by application:

| Application | Energy efficiency | Speedup |
| :--- | :--- | :--- |
| CNN inference | 4x - 34x | 1x - 7.7x |
| RNN inference | 4x - 9x | 0.7x - 4.1x |
| Web search | 1x - 1.95x | 1x - 1.23x |
| Image processing | 1.2x - 22.3x | N/A |
| Intrusion detection | 5x - 52x | 3x - 10x |
| Document filtering | 5.25x | 0.85x |
| Video compression | 5.2x | 8.4x |
| Bzip2 compression | N/A | 1.6x - 2.3x |
| Key-value stores | 2.29x | 1.02x |
| Databases | 1.42x | 1x - 2x |

Reading the table: efficiency gains are almost always larger than speed gains, and some speedups are below 1x (the FPGA is slower than the CPU but uses far less energy). The best cases (intrusion detection) are streaming, bit-level, highly parallel tasks.

---

## Example: Pigasus FPGA Intrusion Detection

**Pigasus** performs intrusion detection/prevention at a **100 Gbps line rate**.

- **Prevention** operates in real time against the live packet stream.
- **Detection** operates offline, against a duplicate of the packet stream.
- Each packet is pattern-matched against a dictionary of known attacks (10K+ rules).
- A pattern may sit in the payload and span packets, so the system needs **TCP stream reassembly** and cross-packet state.
- In software, one core manages only about **1 Gbps**, so 100 Gbps would take on the order of 100 cores. A fixed-function pipeline matching every byte of the stream is a natural fit for an FPGA.

---

## Case Study: Microsoft Azure SDN and AccelNet

### What the Cloud Network Must Do

Azure's software-defined network provides each tenant with:

- **Virtual private networks** with customer-defined IP addresses, requiring translation or encap/decap between virtual and physical IP addresses.
- **Scalable layer 4 load balancers**.
- **Security groups and access control lists**: block network access to services unless explicitly allowed.
- **Virtual routing tables**: redirect incoming packets to specific cores.
- **Bandwidth metering and quality of service (QoS)**: give applications different priority levels at network switches.

### Before Acceleration: Generic Flow Tables (GFT)

- Packet translation and routing was done in software at the hypervisor, using a **match-action** API based on [[Datacenter Systems/Containers/Open vSwitch Network Virtualization|Open vSwitch]]. The action set is configured on the **first packet of every new connection**.
- Strengths: easy to add new services, and functionality can be updated dynamically without rebooting applications.
- Problems:
  - GFT is incompatible with existing hardware NIC virtualization (such as [[Datacenter Systems/IO Virtualization/SR-IOV and IOMMU|SR-IOV]], which bypasses the hypervisor), so every packet had to be forwarded through the hypervisor, which is expensive.
  - It is difficult to find NICs that implement the full range of functionality, especially future functionality.

### Three Industry Solutions

| Company | Approach | Target |
| :--- | :--- | :--- |
| Google **Snap** | Dedicated cores for packet processing, communicating with applications through ring buffers (software) | Mostly in-house applications |
| Microsoft **AccelNet** | Initially an FPGA bump-in-the-wire, based on the earlier Bing FPGA accelerator; the FPGA is now integrated with the NIC | Mostly enterprise VMs |
| Amazon **Nitro** | NIC plus ASIC providing virtualization support | Mostly retail and greenfield VMs |

The choice follows each company's workload: Google controls its applications and can rewrite them for Snap; Microsoft must run unmodified enterprise VMs and wants programmability; Amazon is building new infrastructure and can fix the function in an ASIC.

```mermaid
flowchart LR
    subgraph Host [Host Server]
        VM[Tenant VM]
        HV[Hypervisor]
    end
    NIC[FPGA on NIC: GFT match-action]
    TOR[ToR Switch]
    VM -->|packet| NIC
    HV -.->|installs flow on first packet of connection| NIC
    NIC -->|rewritten packet| TOR
```

After the first packet of a connection sets up its flow entry, later packets are matched and transformed entirely on the FPGA, so they never touch the hypervisor.

### Experience and Lessons

- AccelNet is widely deployed in Azure, integrated on-board the NIC (still as a bump in the wire).
- **Maintainability and live upgrade took half the total project effort.** They were needed to obtain the benefit of high development velocity.
- Many features were added after launch: inline connection startup, virtualization support for RDMA, and more.
- **Treat hardware design as a software development process**: frequent updates and continuous integration.

---

## Deep Dive

- The "bump-in-the-wire" placement means the FPGA sits on the data path between the NIC's network port and the host, seeing every packet without the host's involvement; the reconfigurability of the FPGA is what let Microsoft keep adding features after deployment, which an ASIC NIC could not do.
- The slide's table shows why FPGAs struggle where the CPU is already well matched to the task (databases, key-value stores): there is little CPU overhead to remove.

---

## Industry Standard Terms

| Course term | Industry equivalent |
| :--- | :--- |
| Generic Flow Tables (GFT) | Virtual switch flow cache / match-action pipeline |
| Bump-in-the-wire | Inline accelerator |
| SmartNIC / AccelNet | DPU (data processing unit) |
| Snap | Kernel-bypass userspace networking stack |

---

## Related
- [[Datacenter Systems/Hardware Acceleration/Hardware Acceleration|Hardware Acceleration]]
- [[Datacenter Systems/Containers/Open vSwitch Network Virtualization|Open vSwitch Network Virtualization]]
- [[Datacenter Systems/Datacenter Networking/Network Interface Cards|Network Interface Cards]]
- [[Datacenter Systems/Datacenter Networking/Snap, Swift, and Advanced Congestion Control|Snap, Swift, and Advanced Congestion Control]]
- [[Datacenter Systems/Software Defined Networks|Software Defined Networks]]
