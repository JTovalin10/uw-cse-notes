# Concurrency, Parallelism, and Rust: SIMD and Data Parallelism

Everything so far has spread work across several cores or threads. This note goes the other direction: how **one core** can apply a single instruction to many pieces of data at once. It starts with **Flynn's taxonomy** to place SIMD among the kinds of machines, shows how a vector register is split into **lanes**, covers how Rust exposes SIMD instructions safely (`#[target_feature]`), explains what stops the compiler from **auto-vectorizing** a loop (using DNA **Hamming distance** as the running example), gives a rule for when to write SIMD by hand, and ends with **edit distance** and **GPUs**, which take the idea to its extreme.

---

## Flynn's Taxonomy

**Flynn's taxonomy** classifies computer organizations by their **streams**. A **stream** is a "sequence of items (instruction or data) as executed or operated on by a processor". Crossing one or many instruction streams with one or many data streams gives four classes:

| Class | Instruction streams | Data streams | What it is |
|---|---|---|---|
| **SISD** | Single | Single | A conventional uniprocessor |
| **SIMD** | Single | Multiple | Array and vector processors |
| **MISD** | Multiple | Single | Rare and specialized |
| **MIMD** | Multiple | Multiple | Multiprocessors: several cores or machines, each with its own instruction and data streams |

```mermaid
flowchart TD
    subgraph F [Flynn's Taxonomy]
        direction TB
        A[SISD: one instruction, one datum]
        B[SIMD: one instruction, many data]
        C[MISD: many instructions, one datum]
        D[MIMD: many instructions, many data]
    end
    A -->|add data lanes| B
    A -->|add cores| D
```

- Threads on separate cores (everything in [[Concurrency, Parallelism, and Rust/Threads and Cores/Cores vs Threads|Cores vs Threads]]) are **MIMD**: each core fetches its own instructions.
- **SIMD** is different: **one core** executes **one instruction stream**, but each instruction operates on **many data items** instead of one. This is data parallelism ([[Concurrency, Parallelism, and Rust/Decomposition/Domain Decomposition|domain decomposition]]) pushed down into the hardware of a single core.

---

## SIMD Inside One Core

A **vector register** holds several elements at once, and one instruction works on **every lane** of it simultaneously. A scalar add computes one sum per instruction; a vector add computes one sum per lane per instruction.

```mermaid
flowchart LR
    subgraph S [Scalar: 4 instructions]
        direction TB
        s1["add a0, b0"] --> s2["add a1, b1"] --> s3["add a2, b2"] --> s4["add a3, b3"]
    end
    subgraph V [SIMD: 1 instruction]
        direction TB
        v1["vadd [a0 a1 a2 a3], [b0 b1 b2 b3]"]
    end
```

### Lanes

We partition a register into **lanes** and treat it like a small array. The same bits can be cut different ways:

| Register width | Lane width | Lanes |
|---|---|---|
| 128 bits | 32 bits | 4 |
| 128 bits | 8 bits | 16 |

- The **number of bits is the same**; only how we **interpret** the bits changes. Narrower lanes fit more elements into the same register, so more work happens per instruction.
- To **add two vectors**, the hardware adds the data in each lane independently. It must **know the lane width**, because that decides where one element ends and the next begins.

The code below models a 128-bit register as 16 bytes and adds two registers under both interpretations. The inputs are identical; only the lane width differs.

```rust
// 128-bit "register" as 16 bytes, every byte = 200 in `a` and 100 in `b`.
let a = [200u8; 16];
let b = [100u8; 16];

// 16 lanes of 8 bits: each byte is added on its own and wraps at 256.
fn add_u8_lanes(a: [u8; 16], b: [u8; 16]) -> [u8; 16] {
    let mut out = [0u8; 16];
    for i in 0..16 {
        out[i] = a[i].wrapping_add(b[i]);
    }
    out
}

// 4 lanes of 32 bits: each group of 4 bytes is ONE number.
fn add_u32_lanes(a: [u8; 16], b: [u8; 16]) -> [u8; 16] {
    let mut out = [0u8; 16];
    for l in 0..4 {
        let x = u32::from_le_bytes(a[4 * l..4 * l + 4].try_into().unwrap());
        let y = u32::from_le_bytes(b[4 * l..4 * l + 4].try_into().unwrap());
        out[4 * l..4 * l + 4].copy_from_slice(&x.wrapping_add(y).to_le_bytes());
    }
    out
}

// add_u8_lanes(a, b)  -> [44, 44, 44, 44, ...]   200 + 100 = 300 -> wraps to 44 in each byte
// add_u32_lanes(a, b) -> [44, 45, 45, 45, ...]   the carry out of byte 0 flows into byte 1
```

Same bits in, different bits out. With 8-bit lanes the carry out of a byte is **discarded**; with 32-bit lanes the carry **propagates** into the next byte because those four bytes form a single number. That is why the instruction itself encodes the lane width (`paddb` for bytes, `paddd` for 32-bit words on x86).

### Branches Become Masks

A vector instruction cannot branch per lane, since there is only one instruction stream. Instead, we use **another register of lanes for the branch**: compare each lane against the condition, producing a **bitmask** with a result per lane (all ones where the position matches, all zeros where it does not). We then **bitmask the data** with it, so lanes that fail the condition contribute nothing. The branch is turned into data, and every lane still executes the same instructions.

```rust
// Branchy: the CPU must guess `a[i] > 10` for every element.
let mut sum = 0u32;
for &x in a {
    if x > 10 {
        sum += x as u32;
    }
}

// Mask form: compare gives 0xFF or 0x00 per lane, AND keeps or zeroes the data.
let mut sum = 0u32;
for &x in a {
    let mask = ((x > 10) as u8).wrapping_neg(); // 0xFF if true, 0x00 if false
    sum += (x & mask) as u32;                   // no branch, same result
}
```

The second loop does the same work on every element regardless of the data, and that uniformity is exactly what lets the compiler map it onto lanes.

---

## Using `target_feature` Safely

SIMD instruction sets differ between CPUs (for example AVX2, or `popcnt` for counting set bits), so Rust cannot assume every machine has them.

- `#[target_feature(enable = "avx2, popcnt")]` on a function tells the compiler it **may use those instructions** inside that function.
- Running such a function on a CPU **without** those features is **undefined behavior**, because the CPU would execute an instruction it does not implement. So calling it requires `unsafe`, unless the caller is itself compiled with the same features. See [[Concurrency, Parallelism, and Rust/Introduction to Rust/Threads and Shared State in Rust#Unsafe Rust|Unsafe Rust]]: in an `unsafe` block you promise what the compiler cannot check.
- The safe pattern is to **check at run time and keep a scalar fallback**: ask the CPU whether it has the features, call the fast function only if it does, and otherwise run the plain loop.
- There is a library that checks the CPU's feature registers for us, but it requires **more branches** to make sure we have the correct thing. That check is cheap if done once outside the hot loop.

```mermaid
flowchart TD
    A[Program starts or function called] --> B{CPU has avx2 and popcnt?}
    B -->|yes| C["unsafe call to #[target_feature] function"]
    B -->|no| D[Scalar fallback loop]
    C --> E[Result]
    D --> E
```

```rust
// Fast path: the compiler may emit AVX2 and popcnt instructions in here.
#[cfg(target_arch = "x86_64")]
#[target_feature(enable = "avx2,popcnt")]
unsafe fn hamming_fast(a: &[u8], b: &[u8]) -> usize {
    // body is written like normal Rust; the compiler is now allowed
    // to vectorize it with AVX2 and use popcnt
    a.iter().zip(b).filter(|(x, y)| x != y).count()
}

// Fallback: runs on any CPU.
fn hamming_scalar(a: &[u8], b: &[u8]) -> usize {
    a.iter().zip(b).filter(|(x, y)| x != y).count()
}

// Safe wrapper: check ONCE at run time, then dispatch.
pub fn hamming(a: &[u8], b: &[u8]) -> usize {
    #[cfg(target_arch = "x86_64")]
    {
        if is_x86_feature_detected!("avx2") && is_x86_feature_detected!("popcnt") {
            // SAFETY: we just verified the CPU supports both features.
            return unsafe { hamming_fast(a, b) };
        }
    }
    hamming_scalar(a, b)
}
```

The `unsafe` is confined to one line, and the `// SAFETY:` comment states the promise we are making: the run-time check above it is what makes the call sound. Callers of `hamming` never see `unsafe`.

---

## What Stops Auto-Vectorization

Rust (through the compiler backend) attempts to find loops it can vectorize on its own. Certain choices prevent it, and the running example is **Hamming distance** between two DNA sequences: count the positions where the bases differ.

### Data Layout

How we represent the sequence decides whether the loop is vectorizable:

| Representation | Cost per base | Effect |
|---|---|---|
| `Vec` of a base type | 1 byte | Fixed-size elements, so many fit in one register and lanes line up |
| `Vec<char>` | 4 bytes | Four times the memory traffic, and fewer elements per register |
| `String`, walked with `.chars()` | Variable | `.chars()` **decodes UTF-8**, one **variable-length** character at a time, so the position of element `i+1` depends on decoding element `i` and the loop cannot be split into lanes |

```rust
// 1 byte per base: fixed size, contiguous, vectorizable.
#[derive(Clone, Copy, PartialEq, Eq)]
#[repr(u8)]
enum Base { A, C, G, T }

fn hamming_bases(a: &[Base], b: &[Base]) -> usize {
    a.iter().zip(b).filter(|(x, y)| x != y).count()
}

// 4 bytes per base: same logic, 4x the memory traffic.
fn hamming_chars(a: &[char], b: &[char]) -> usize {
    a.iter().zip(b).filter(|(x, y)| x != y).count()
}

// Variable-length UTF-8: must decode sequentially to find each character.
fn hamming_str(a: &str, b: &str) -> usize {
    a.chars().zip(b.chars()).filter(|(x, y)| x != y).count()
}
```

The takeaway: SIMD needs **fixed-size elements in contiguous memory**. Variable-length encodings force sequential decoding.

### Early Exit

Writing the loop to **stop counting once mismatches are found** (for example, give up when the distance exceeds a threshold) looks like an optimization but **prevents vectorization**: each iteration now depends on the previous result through a branch. Worse, these data-dependent branches are hard to predict, and **branch mispredictions kill performance**. Counting every position with no early exit is branch-free and vectorizes cleanly.

```rust
// Early exit: looks smart, but the loop can leave at any iteration,
// so the compiler cannot process several elements per step.
fn hamming_early_exit(a: &[Base], b: &[Base], limit: usize) -> Option<usize> {
    let mut d = 0;
    for (x, y) in a.iter().zip(b) {
        if x != y {
            d += 1;
            if d > limit {
                return None;          // data-dependent branch
            }
        }
    }
    Some(d)
}

// Branch-free: every iteration does the same work, so lanes can run together.
fn hamming_branchfree(a: &[Base], b: &[Base]) -> usize {
    a.iter().zip(b).map(|(x, y)| (x != y) as usize).sum()
}
```

If the threshold really matters, compare it **once after** the loop (`hamming_branchfree(a, b) > limit`) instead of inside it.

```mermaid
flowchart LR
    subgraph E [Early exit loop]
        direction TB
        e1[Compare element] --> e2{Mismatch?}
        e2 -->|yes| e3{Over limit?}
        e2 -->|no| e1
        e3 -->|yes| e4[Return None]
        e3 -->|no| e1
    end
    subgraph B [Branch-free loop]
        direction TB
        b1[Compare lanes] --> b2[Add to counter lanes] --> b3[Next chunk]
    end
```

---

## When to Write SIMD Yourself

1. **Write the plain loop first and measure.** The compiler often vectorizes it already.
2. **Check the assembly**, and try `target-cpu=native` (only valid if the binary will run on that same CPU, since it enables every feature the build machine has).
3. Hand-written **intrinsics** have real costs:
   - They need `unsafe`, and separate code for **each instruction set**.
   - They are **harder to read, test, and change**.
4. Reserve them for a **hot loop** where measurement shows the compiler's version is not good enough.

Commands for steps 1 and 2:

```bash
# Build with the host CPU's full feature set (do not ship this to other machines)
RUSTFLAGS="-C target-cpu=native" cargo build --release

# Inspect the generated assembly for the function; look for ymm/xmm registers
# and instructions like vpcmpeqb, vpaddb, vpmovmskb
cargo install cargo-show-asm
cargo asm --release my_crate::hamming_branchfree
```

If the assembly is full of vector registers (`xmm`, `ymm`), the compiler already did the work and an intrinsics version is not worth writing.

---

## Edit Distance

**Edit distance** counts the minimum edits needed to turn one sequence into another. It is similar to Hamming distance, but it **requires a 2D table** (one axis per sequence) instead of a single pass comparing position `i` to position `i`. Each cell depends on neighbouring cells, which makes it harder to vectorize than Hamming distance. The code is in the Deep Dive.

---

## GPUs: SIMD on Steroids

A **GPU** takes the data-parallel idea to the extreme:

- **Thousands of cores**, each with a **lower clock** than a CPU core.
- **Tuned for throughput** (total work per second) rather than the latency of a single thread.
- Per the lecture: **no cache** (little cache compared to a CPU, so it hides memory latency by switching among many threads instead).
- Uses **SIMT** (single instruction, multiple threads): many lightweight threads run the same instruction in lockstep, which looks like SIMD with a thread per lane.

| | CPU core | GPU |
|---|---|---|
| Core count | Few | Thousands |
| Clock | High | Lower |
| Optimized for | Latency | Throughput |
| Best workload | Branchy, irregular | Same operation over huge data |

---

## Formal Analysis

### Formal Definition

For sequences $a, b$ of equal length $n$:

$$d_H(a, b) = \sum_{i=0}^{n-1} [a_i \neq b_i]$$

where $[P]$ is 1 if $P$ holds and 0 otherwise. With lane count $L$, a SIMD loop evaluates $L$ terms of the sum per instruction, so it needs about $\lceil n / L \rceil$ iterations instead of $n$.

### Simplified Explanation

Line the two strings up, count the spots where they disagree, and do many spots per instruction instead of one.

---

## Deep Dive

Material beyond what was covered in class.

### Hand-Written Intrinsics

What "hand-written intrinsics" look like for the byte-compare Hamming loop with AVX2. Each `_mm256_*` call maps to roughly one instruction, processing 32 bytes at a time.

```rust
#[cfg(target_arch = "x86_64")]
#[target_feature(enable = "avx2,popcnt")]
unsafe fn count_matches_avx2(a: &[u8], b: &[u8]) -> usize {
    use std::arch::x86_64::*;
    let mut matches = 0usize;
    let mut i = 0;

    // main loop: 32 bytes (32 lanes of 8 bits) per iteration
    while i + 32 <= a.len() {
        let va = _mm256_loadu_si256(a.as_ptr().add(i) as *const __m256i);
        let vb = _mm256_loadu_si256(b.as_ptr().add(i) as *const __m256i);
        let eq = _mm256_cmpeq_epi8(va, vb);          // 0xFF in lanes that match
        let bits = _mm256_movemask_epi8(eq) as u32;  // one bit per lane
        matches += bits.count_ones() as usize;       // popcnt
        i += 32;
    }

    // tail loop: leftover elements when len is not a multiple of 32
    while i < a.len() {
        matches += (a[i] == b[i]) as usize;
        i += 1;
    }
    matches
}

// hamming distance = len - matches
```

Note how this uses every idea above: lanes (32 x 8-bit), a **mask** from `cmpeq` instead of a branch, `popcnt` to count the set bits, and `target_feature` so the whole thing needs `unsafe` and a run-time check. It is also about 20 lines versus one for the iterator version, which is the cost the lecture warns about.

### Edit Distance in Rust

The 2D table, filled row by row. For strings $a, b$: $D[i][j] = \min(D[i-1][j] + 1,\ D[i][j-1] + 1,\ D[i-1][j-1] + [a_i \neq b_j])$.

```rust
fn edit_distance(a: &str, b: &str) -> usize {
    let a: Vec<char> = a.chars().collect();
    let b: Vec<char> = b.chars().collect();

    // d[i][j] = edits to turn the first i chars of a into the first j chars of b
    let mut d = vec![vec![0usize; b.len() + 1]; a.len() + 1];
    for i in 0..=a.len() { d[i][0] = i; }   // delete everything
    for j in 0..=b.len() { d[0][j] = j; }   // insert everything

    for i in 1..=a.len() {
        for j in 1..=b.len() {
            let substitute = d[i - 1][j - 1] + (a[i - 1] != b[j - 1]) as usize;
            let delete     = d[i - 1][j] + 1;
            let insert     = d[i][j - 1] + 1;
            d[i][j] = substitute.min(delete).min(insert);
        }
    }
    d[a.len()][b.len()]
}

// edit_distance("kitten", "sitting") == 3
```

Each cell reads its **left, upper, and upper-left** neighbours, so a row cannot be computed lane-by-lane: `d[i][j]` needs `d[i][j-1]` from the same row. Cells on the same **anti-diagonal** are independent of each other, so SIMD implementations sweep the table diagonally, one diagonal per vector.

### Other Notes

- **Why the GPU "no cache" claim is loose.** Real GPUs do have caches (L1/L2 and fast shared memory), just small relative to the number of threads. The design point is that thousands of resident threads hide memory latency: when one stalls, another runs.
- **Tail loops.** When $n$ is not a multiple of the lane count, compilers emit a scalar **tail loop** for the leftover elements, as in the intrinsics example above.
- **Portable SIMD.** Rust's `std::simd` (nightly) offers types like `u8x32` that compile to the right instructions on each architecture, avoiding per-ISA `unsafe` code.

---

## Industry Standard Terms

| Course term | Industry equivalent |
|---|---|
| Vector register | SIMD register (SSE `xmm`, AVX `ymm`, ARM NEON `v`) |
| Lane | Vector element / SIMD lane |
| Bitmask the data | Predication / masked operation |
| `#[target_feature]` | Function multiversioning / runtime CPU dispatch |
| Hand-written SIMD | Intrinsics (`std::arch`, `core::arch`) |
| SIMT | Warp-based execution (NVIDIA warps, AMD wavefronts) |
| Hamming distance | Mismatch count / popcount of XOR |

---

## Related

- [[Concurrency, Parallelism, and Rust/Threads and Cores/Cores vs Threads|Cores vs Threads]]: MIMD parallelism across cores
- [[Concurrency, Parallelism, and Rust/Decomposition/Domain Decomposition|Domain Decomposition]]: splitting data across workers
- [[Concurrency, Parallelism, and Rust/Introduction to Rust/Threads and Shared State in Rust|Threads and Shared State in Rust]]: `unsafe` and undefined behavior
- [[Concurrency, Parallelism, and Rust/Memory Models/Cache Coherence|Cache Coherence]]: cache lines and false sharing
- [[Concurrency, Parallelism, and Rust/Scaling and Async/Concurrency at Scale|Concurrency at Scale]]: scaling across cores with pools
- [[Concurrency, Parallelism, and Rust/Scaling and Async/Profiling and GPUs|Profiling, Memory Layout, and GPUs]]: profiling, cache lines, SIMT and warps, and the performance checklist
