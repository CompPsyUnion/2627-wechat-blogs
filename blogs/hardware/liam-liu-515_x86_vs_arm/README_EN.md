# x86 and ARM: An Engineering Ledger from Instruction Encoding to Memory Models

Technical commentary · Instruction set architectures

The easiest way to explain x86 and ARM is to say “CISC versus RISC.” That distinction had some explanatory power in the 1990s. Today it only gets us so far. Many modern x86 front ends translate variable-length instructions into micro-operations, while ARM keeps adding instructions that combine operations. To understand these two families, let's look at where they came from, then tally four items on the engineering ledger — decoding, registers, memory models and atomic primitives.

## 1. The origins of x86 — a reluctant compromise on backward compatibility

Intel released the 8086 in 1978. It even supplied an automatic translation tool to help customers migrate their 8080 assembly source, though the two processors were not binary compatible. Looking after existing users became a family trait.

The name “x86” comes from the model numbers themselves — 8086, 80186, 80286, 80386…

The 80386 took the family to 32 bits in 1985. In 2003, AMD implemented its 64-bit extension, AMD64, in K8 processors. Intel eventually followed AMD's lead. If that history tells us anything, it's that compatibility has always mattered more to x86 than elegance. For enterprises and users of specialized software, no benchmark captures the full value of that promise.

## 2. The origins of ARM — a computer in search of a chip

Meanwhile, Britain's Acorn had built its home computer business around the 6502 and released the BBC Micro in 1981. By 1983, it was looking for a successor. The chips on offer were too expensive, too slow or too power-hungry.

So Acorn built its own. Sophie Wilson designed the instruction set and Steve Furber handled the hardware. The first ARM1 arrived in April 1985 with only about 25,000 transistors on the entire chip.

ARM originally stood for Acorn RISC Machine. In 1990, Acorn, Apple and VLSI formed Advanced RISC Machines, which built its business around licensing intellectual property. Apple's Newton used an ARM6-family processor. You know the rest.

## 3. The original bets behind CISC and RISC

The thinking behind CISC went like this. Memory was expensive, compilers were weak and programmers wrote assembly by hand. In 1978, making one instruction do more work was a smart move. Programs could be smaller, and people were willing to memorize the instruction set anyway.

RISC took the opposite bet. Compilers would improve, so hardware could stay simple. Regular instruction formats, explicit loads and stores, and plenty of registers shifted some complexity to the compiler and made it easier to build regular pipelines. Berkeley RISC and Stanford MIPS both took this route.

Remember, though, that the assumptions kept changing. Memory got cheaper, compilers improved, and the approaches began to converge. In 1995, the Pentium Pro introduced the P6 microarchitecture, translating x86 instructions into micro-operations and executing them out of order. Think of it as a CISC shell around a RISC core. ARM added the compact Thumb instruction set to the ARM7TDMI, using fixed 16-bit encodings to improve code density over the original 32-bit instructions.

## 4. The register budget — what a function call costs

```c
int mul8(int a, int b, int c, int d, int e, int f, int g, int h) {
    return a * b + c * d + e * f + g * h;
}
```

Here are two possible results for the same source compiled with `clang -O2` without inlining. Under the System V AMD64 ABI, x86-64 passes the first six integer arguments in registers and the last two on the stack. The example takes eight instructions excluding the return. Under AAPCS64, all eight arguments fit in w0–w7. With `madd` combining multiplication and addition, the AArch64 example takes four instructions excluding the return.

x86-64:

```asm
mul8:
    movl  16(%rsp), %eax      # argument 8 from stack
    imull %esi, %edi
    imull %ecx, %edx
    leal  (%rdx,%rdi), %ecx
    imull %r9d, %r8d
    addl  %r8d, %ecx
    imull 8(%rsp), %eax       # argument 7 from stack
    addl  %ecx, %eax
    retq
```

AArch64:

```asm
mul8:
    mul   w8, w1, w0
    madd  w8, w3, w2, w8      // multiply and add
    madd  w8, w5, w4, w8
    madd  w0, w7, w6, w8
    ret
```

Traditional x86-64 has 16 general-purpose registers, one of which serves as the stack pointer. AArch64 starts with 31. The ABI determines when arguments move to the stack. Multiply-add instructions and addressing modes also affect the instruction count. Optimizations such as inlining can eliminate some call overhead.

## 5. Code density — what variable and fixed lengths cost

For `return 0x12345678;`, the x86-64 sequence takes just six bytes including the return. In the AArch64 example, mov and movk each supply a 16-bit piece. Including the return brings the total to twelve bytes.

x86-64 assembly and machine code:

```asm
; b8 78 56 34 12    c3
mov eax, 0x12345678
ret
```

AArch64 assembly and little-endian machine code:

```asm
mov  w0, #0x5678           // 00 cf 8a 52
movk w0, #0x1234, lsl #16  // 80 46 a2 72
ret                        // c0 03 5f d6
```

The bill comes due at the other end. Hardware can locate variable-length instruction boundaries in parallel, but that takes front-end area and power. Some Intel and AMD processors cache micro-operations so hot code can skip repeated decoding. Here x86 trades front-end complexity for density, while AArch64's fixed lengths simplify parallel decoding. Density pays when mobile instruction caches are tight. Decode bandwidth pays on wide server cores.

## 6. SIMD and atomic primitives

Take the same array addition. A 256-bit AVX2 vpaddd adds eight pairs of 32-bit integers and can take a memory source operand, combining a load and arithmetic in one instruction. With 128-bit NEON vectors, `add v0.4s, v1.4s, v2.4s` adds four pairs. ARM can also use ldp and stp for paired memory accesses. AVX-512 supports 512-bit vectors. SVE and SVE2 let implementations choose vector lengths from 128 to 2,048 bits. Vector-length-agnostic code lets one binary accommodate different widths.

Atomics make the contrast even clearer. For `atomic_fetch_add(&counter, 1)` on a 32-bit atomic counter, x86-64 can perform the increment in one instruction if the caller discards the old value.

```asm
inc:
    lock incl counter(%rip)   # atomic increment, old value unused
    retq
```

For aligned accesses to ordinary write-back memory, operations with the lock prefix typically rely on cache coherence to guarantee atomicity. ARMv8.0-A can use an LL/SC loop.

```asm
inc:
    adrp  x8, counter
    add   x8, x8, :lo12:counter
1:  ldaxr w9, [x8]            // load exclusive
    add   w9, w9, #1
    stlxr w10, w9, [x8]       // conditional store, nonzero on failure
    cbnz  w10, 1b             // retry
    ret
```

ldaxr establishes an exclusive reservation. If the conditional store stlxr fails, it returns a nonzero status and the code retries. Even if another core changes the same location from A to B and back to A in between, it breaks that reservation. This doesn't make the whole algorithm immune to ABA. Exclusive stores can also fail spuriously, and retries cost time under contention. Armv8.1-A introduced LSE, giving us single-instruction options such as ldadd and cas.

## 7. The memory model — the difference that matters most and is easiest to miss

Assume one publisher that publishes only once.

```c
int data, ready;
void publish(void) {
    data = 42;
    __atomic_store_n(&ready, 1, __ATOMIC_RELEASE);
}
int consume(void) {
    return __atomic_load_n(&ready, __ATOMIC_ACQUIRE) ? data : 0;
}
```

The globals start at zero. Once the acquire load reads the 1 written by the release store, the reader will see 42. For ordinary write-back memory, the x86-64 publisher typically needs just two ordinary movl instructions with no additional fence. Total Store Order (TSO) preserves store order. Release semantics still constrain compiler reordering.

```asm
publish:
    movl $42, data(%rip)
    movl $1,  ready(%rip)     # no extra fence
    retq
```

AArch64 commonly uses stlr on the writing side and ldar on the reading side.

```asm
// address and constant setup omitted
// x8=&ready, x9=&data, in publish w10=1 and w11=42
publish:
    str   w11, [x9]
    stlr  w10, [x8]           // store-release
    ret
consume:
    ldar  w8, [x8]            // load-acquire
    cbz   w8, 1f
    ldr   w0, [x9]
    ret
1:  mov   w0, wzr
    ret
```

ARM's weak memory model leaves more room for reordering. On x86, TSO makes some assembly-level reasoning easier. Scaling across chiplets in a NUMA system with dozens of cores also depends on the interconnect, cache coherence and workload. Some legacy concurrent code happens to work under TSO and fails intermittently after a port to ARM. Those bugs are hard to reproduce. A data race in the C or C++ source means undefined behavior even on x86.

## 8. Microarchitecture, business models and what comes next

Beyond encoding, start with decode width, the out-of-order window and the frequency–voltage curve. Some large x86 cores combine deep out-of-order execution with high clock rates. If higher clocks require higher voltage, the bill climbs quickly. At fixed switching activity, capacitance and frequency, dynamic power rises roughly with the square of voltage. ARM designs vary. Cortex-X targets peak performance, Neoverse V targets high-performance servers, and some Apple performance cores use wide decoders and large instruction windows to raise instructions per cycle.

One misconception needs clearing up. Energy efficiency is a design goal. The instruction set alone cannot predict it. Designers can build efficient, density-optimized x86 cores too. Attributing the gap to RISC versus CISC gets the causality backwards.

Then there's the business model. Arm offers core licenses, architecture licenses and POP IP physical implementation solutions. Companies can decide how much design work to take on. Intel and AMD supply most mainstream x86 processors for PCs and servers. That concentrates software support efforts and ties the industry's pace to two product roadmaps.

Thin laptops compete on battery life, compatibility and peak performance. Workstations, games and industrial computing depend on software and device support. Data centers reckon with total cost of ownership. Watch three developments. CXL supports memory expansion and UCIe standardizes chiplet links within a package. RISC-V competes for new designs with an open, extensible instruction set. Heterogeneous computing shifts attention to how NPU throughput, memory bandwidth and software work together.

## Conclusion

From Intel's compromises in 1978 to ease migration of 8080 source code to Acorn's ARM1 with roughly 25,000 transistors in 1985, each architecture's past is written into its present. Both can run fast. Where they differ is in those four accounts — decode budget, register budget, memory ordering and atomic primitives. Each choice has a payoff and a price.

I judge a chip by one measure. How much useful throughput can it deliver within the constraints of power, cost and the software stack?

There is no universal winner. The constraints change.
