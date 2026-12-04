# Hardware Acceleration: Bitcoin and ASIC Clouds

**ASIC Clouds** are datacenters of application-specific chips. Bitcoin mining is the clearest example because its proof-of-work puzzle is a fixed algorithm that is worth real money to compute faster, so it drove hardware from CPUs all the way to custom silicon.

---

## Bitcoin Goal

**Bitcoin** is electronic money without trust; a **blockchain** is contracts without trust. It is a system with a market value around $1.2T, created from a paper and some code.

Suppose a penny were just a string of bits. What is hard technically?

- **Forgery**: what keeps someone creating many copies?
- **Double spending**: what keeps someone from using the bits twice?
- **Theft**: what keeps someone from learning the bits and spending them?

And socially/economically: why does the bit string have value, how is it converted to cash, who pays for the infrastructure that assigns strings of bits, what is the monetary policy, and what about laws (taxes, money laundering, drugs, terrorists).

## Cryptographic Building Blocks

### Public Key Encryption (RSA, PGP)

Keys come in pairs, one per principal: **public** (published) and **private** (secret to the owner). Encrypting with one key is decrypted with the other. You cannot derive the private key from the public key, a message $M$, or $(M)^{K_{private}}$. **Signing with the private key authenticates**: anyone can verify with the public key.

### Message Digests (MD5, SHA)

A **message digest** is a cryptographic checksum for integrity: small relative to the message (SHA: 512 bits) and **one-way**, so it is infeasible to find two messages with the same digest. The padded message is split into 512-bit blocks, and a transform is applied block by block starting from an initial digest, chaining each result into the next.

## From Ecash to a Public Ledger

**Ecash with a trusted intermediary (bank)**:
- Ellis withdraws a coin; the bank gives a unique serial number signed with the bank's private key.
- Ellis signs a certificate with his private key.
- Jialin checks with the bank that the serial number is valid (belongs to Ellis) and not already double spent.

**Do we have to trust the bank?** Replace the bank with a visible log of all operations: a **replicated public ledger (block chain)** with every transfer in sequence.
- To transfer a coin, Ellis signs a block and adds it to the chain: hash of the previous chain, Jialin's public key, coin number.
- To pass it on, Jialin signs a block: hash of the previous chain, Doug's public key, coin number.
- Jialin and Doug can read any up-to-date replica to check that the transfer is a valid coin owned by Ellis or Jialin.

```mermaid
flowchart LR
    B1[Block: prev hash, Jialin pubkey, coin N, signed Ellis] --> B2[Block: hash of B1, Doug pubkey, coin N, signed Jialin]
    B2 --> B3[Next block ...]
```

## Managing the Replicated Log

- Replicas are run by (greedy) volunteers. Double spending is detected, **provided a majority of replicas do not collude**, so the design must make it hard for anyone to control a majority.
- Limitations: few transactions per second, and no "backsies" (transfers cannot be undone).
- Every new operation is sent to one replica and rebroadcast to all; anyone can validate the log. But how does Ellis know a replica is up to date?
- Bitcoin **slows the system down** to reduce the chance of conflicting updates: one update every 10 minutes. Conflicts might still happen. For higher throughput, transactions are batched.

## Proof of Work

How do you get a large number of replicas? Make participation profitable:

- Replicas solve a public **puzzle**. Whoever finishes first **signs the next (batch of) operations** in the log and receives a reward (currently 3.125 bitcoins, or about $185K at the time of the lecture).
- Puzzle: find a nonce such that $SHA256(msg \mathbin\Vert nonce)$ begins with a required run of leading zeros (the slide states 80).
- SHA is a cryptographic hash, so there is **no easier way to find a match than to guess**. The expected number of guesses grows exponentially with the number of required zeros, and the difficulty is tuned so the whole network takes about 10 minutes per block.

---

## Bitcoin Hardware Progression

**CPU, then GPU, then FPGA, then low-tech VLSI, then high-tech VLSI (ASIC).**

- Market price: **1 petahash of SHA-256 = $0.01**.
- The network consumes **180 TWh/year, about 0.5% of worldwide energy production**.

Because the work is a single, never-changing function and revenue is proportional to hashes per second, every step toward more specialized hardware paid for itself: this is the extreme end of [[Datacenter Systems/Hardware Acceleration/Hardware Acceleration|the acceleration spectrum]].

---

## ASIC Cloud Architecture

An **ASIC Cloud** is a datacenter built from many replicated application-specific chips. The hierarchy from the paper (Figure 2):

- **Machine room** contains **42U racks** of 1U **servers**.
- Each server has a PSU, DC/DC converters, fans, thermal sensors, an oscillator, an FPGA or microcontroller as control plane, and an off-PCB interface.
- Each **ASIC** contains **Replicated Compute Accelerators (RCAs)**, connected by an on-ASIC network, with PLL/clock and power grid; ASICs are connected by an on-PCB network and router.

```mermaid
flowchart TD
    MR[Machine room] --> RK[42U rack]
    RK --> SV[1U server: PSU, DC/DC, fans, sensors, FPGA or uC control plane]
    SV -->|on-PCB network| AS[ASIC]
    AS -->|on-ASIC network| RCA[Replicated Compute Accelerators]
```

Why ASIC Clouds are feasible as a business:

- The hardware **can be co-designed with fewer unknowns**, with no need to accommodate varying customer environments (energy cost, temperature, customs and certifications, 220V/110V, setup guides, tech support).
- This enables optimizations that trade off cost, energy efficiency, and performance.
- Bring-up time is greatly shortened.
- Since an ASIC Cloud may occupy only a tiny part of a datacenter, it has little flexibility in dictating the machine room's parameters, so the paper uses a modified standard warehouse-scale computer model.

## CPU Cloud vs GPU Cloud vs ASIC Cloud

(Table 7 of the paper. Lifetime is 3 years for CPU/GPU, 1.5 years for the 28nm ASIC.)

| Application | Hardware | Performance | Power (W) | Cost ($) | Power per op/s | Cost per op/s | TCO per op/s |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Bitcoin (GH/s) | 2x Core i7 3930K | 0.13 | 310 | 1,272 | 2,385 | 9,785 | 20,192 |
| Bitcoin (GH/s) | AMD 7970 GPU | 0.68 | 285 | 400 | 419 | 588 | 3,404 |
| Bitcoin (GH/s) | 28nm ASIC | 7,341 | 3,731 | 7,901 | 0.51 | 1.08 | 3.22 |
| Litecoin (MH/s) | 2x Core i7 3930K | 0.2 | 400 | 1,272 | 2,000 | 6,360 | 16,698 |
| Litecoin (MH/s) | AMD 7970 GPU | 0.63 | 285 | 400 | 452 | 635 | 3,674 |
| Litecoin (MH/s) | 28nm ASIC | 1,164 | 3,401 | 12,620 | 2.92 | 10.8 | 23.7 |
| Video transcode (Kfps) | Core i7 4790K | 0.0018 | 155 | 725 | 88,571 | 414,286 | 756,489 |
| Video transcode (Kfps) | 28nm ASIC | 159 | 1,654 | 6,482 | 10.4 | 40.9 | 87.0 |
| Conv. neural net (TOps/s) | NVIDIA Tesla K20X | 0.26 | 225 | 3,300 | 865 | 12,692 | 8,499 |
| Conv. neural net (TOps/s) | 28nm ASIC | 235 | 1,811 | 2,538 | 7.70 | 10.8 | 42.6 |

Observations:
- The ASIC draws more total power than a CPU or GPU server (it packs far more compute into the same box), yet per unit of work it is orders of magnitude cheaper in power, cost, and TCO. For Bitcoin, TCO per GH/s falls from 20,192 (CPU) to 3,404 (GPU) to 3.22 (ASIC).
- The ASIC lifetime is **shorter** (1.5 years), because the competitive landscape moves quickly, yet it still wins.
- The smallest gap is for convolutional neural nets (TCO 8,499 vs 42.6), where the GPU is already a specialized design.

---

## Formal Analysis: Proof of Work

### Formal Definition
Find $nonce$ such that $SHA256(msg \mathbin\Vert nonce) = 0^{k} \cdots$ (the first $k$ bits are zero). Expected work: $2^{k}$ hash evaluations.

### Simplified Explanation
Keep guessing numbers until the scrambled result happens to start with enough zeros. Nothing shortcuts the guessing, so whoever guesses fastest wins, and speed means hardware.

---

## Deep Dive

- The comparison with the [[Datacenter Systems/Hardware Acceleration/Components/TPUs|TPU]] is instructive: both are ASICs, but the TPU must survive models changing over its 3 year service life, so it keeps programmability, while a Bitcoin ASIC can hard-wire one function because SHA-256 will not change.
- Proof of work replaces the usual membership and agreement protocol of [[Distributed Systems/Index|distributed consensus]] (e.g., Paxos or Raft with a fixed replica set) with a lottery: the winner of the puzzle proposes the next log entry, which is how a system of anonymous volunteers can agree.

---

## Industry Standard Terms

| Course term | Industry equivalent |
| :--- | :--- |
| Block chain / replicated public ledger | Distributed ledger / blockchain |
| Proof of work | Nakamoto consensus (PoW) |
| Message digest | Cryptographic hash function |
| RCA | Processing element / compute tile |
| TCO per op/s | Cost efficiency metric |

---

## Related
- [[Datacenter Systems/Hardware Acceleration/Hardware Acceleration|Hardware Acceleration]]
- [[Datacenter Systems/Hardware Acceleration/Components/GPUs and Deep Learning Accelerators|GPUs and Deep Learning Accelerators]]
- [[Datacenter Systems/Hardware Acceleration/Components/FPGAs and AccelNet|FPGAs and AccelNet]]
