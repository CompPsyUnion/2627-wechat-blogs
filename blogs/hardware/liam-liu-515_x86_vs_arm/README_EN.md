# x86 and ARM: An Engineering Ledger from Instruction Encoding to Memory Models

Here are the compilation results for two very simple C functions.

The first function takes eight integer inputs, multiplies them in pairs, and adds the products. After compilation, the x86-64 version requires the CPU to execute 8 instructions, while the AArch64 version requires only 4.

The second function takes no inputs and simply returns the fixed number 0x12345678. After compilation, the x86-64 version occupies 6 bytes, while the AArch64 version occupies 12 bytes.

One compares “how many instructions,” and the other compares “how much space,” and the results are exactly opposite. Where do the extra instructions and bytes go?

## 1. How x86 came to value compatibility

When Intel released the 8086 in 1978, customers couldn’t run their existing 8080 binaries on it. To spare them some rewriting, Intel even supplied a tool to translate 8080 assembly source into 8086 assembly.

The name “x86” comes from the model numbers themselves — 8086, 80186, 80286, 80386…

The 80386 took the family to 32 bits in 1985. In 2003, AMD shipped its 64-bit extension, AMD64, in K8 processors. Intel followed. This time, with operating system support, customers could keep running their existing 32-bit programs on the new 64-bit hardware.

## 2. Why Acorn designed a processor

In 1981, the British company Acorn launched the BBC Micro with a 6502 processor. By 1983, Acorn needed a processor for its next generation of computers. The engineers tried several chips on the market and found none that suited them.

So Acorn built its own. Sophie Wilson designed the instruction set and Steve Furber handled the hardware. The first ARM1 arrived in April 1985 with only about 25,000 transistors on the entire chip.

ARM originally stood for Acorn RISC Machine. In 1990, Acorn, Apple and VLSI founded Advanced RISC Machines. Its business was licensing processor designs. Apple went on to use the ARM610 in its first Newton MessagePad.

## 3. Complex and reduced instruction sets

When memory was expensive, assembly programmers had good reason to keep programs small. On x86, a single instruction can fetch a number from memory and multiply it by a register value. Combining the two operations is typical of a complex instruction set computer (CISC).

Berkeley RISC and Stanford MIPS helped establish a different approach, reduced instruction set computing (RISC). On a modern Arm processor, the same operation takes a load followed by a multiply. That’s one extra instruction, but the multiply needs no memory address.

Intel later built the Pentium Pro to decode x86 instructions into micro-operations and execute them out of order. ARM had its own reasons to care about code size and added 16-bit Thumb instructions to the ARM7TDMI.

For the rest of this comparison, we’ll look at x86-64 and AArch64, Arm’s 64-bit execution state. You can see the differences between the two architectures even in C, starting with the way a function gets its arguments.

## 4. Where did the seventh argument go?

```c
int mul8(int a, int b, int c, int d, int e, int f, int g, int h) {
    return a * b + c * d + e * f + g * h;
}
```

Assume the compiler hasn’t inlined `mul8`. In the two sample listings below, try to spot the last term, `g * h`.

x86-64 (System V AMD64 calling convention)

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

AArch64 (AAPCS64 calling convention)

```asm
mul8:
    mul   w8, w1, w0
    madd  w8, w3, w2, w8      // w8 = d * c + w8
    madd  w8, w5, w4, w8
    madd  w0, w7, w6, w8
    ret
```

Of the 16 traditional x86-64 general-purpose registers, the System V AMD64 convention uses six for integer arguments. That leaves `g` and `h` on the stack. Switch to the default Windows x64 convention and the same function uses the stack starting at argument five.

Two values to read, yet only one `movl`. It loads `h` from `16(%rsp)` into `%eax`. Look at instruction seven. The multiply, `imull 8(%rsp), %eax`, takes `g` directly from the stack and multiplies it by `h`. Two stack reads cost just one separate load instruction.

Where did the other three instructions go? AArch64 has 31 general-purpose registers. Under AAPCS64 the eight arguments fit exactly in `w0` through `w7`. Follow `w8` down the listing. Each `madd` adds a new product to the running total. That accounts for all three separate additions in the x86-64 listing.

## 5. How many bytes does an instruction take?

Now try `return 0x12345678;`. x86-64 instructions vary in length. Here the `movl` takes five bytes and the `retq` that follows takes just one.

```asm
movl $0x12345678, %eax    # b8 78 56 34 12
retq                      # c3
```

In AArch64, every A64 instruction is four bytes long. Here `mov` supplies the low 16 bits and `movk` fills in the high 16. With `ret`, that makes twelve bytes. The comments show the bytes in little-endian order.

```asm
mov  w0, #0x5678           // 00 cf 8a 52
movk w0, #0x1234, lsl #16  // 80 46 a2 72
ret                        // c0 03 5f d6
```

Where does the second instruction start? In A64, advance four bytes. On x86, the front end has to work out how long this particular `movl` is. Finding boundaries in parallel takes extra hardware. Some Intel and AMD processors also cache decoded micro-operations to avoid repeatedly decoding hot code.

## 6. SIMD and atomic primitives

For an array sum, one 256-bit AVX2 `vpaddd` adds eight pairs of 32-bit integers and can read one source operand from memory. With 128-bit NEON vectors, `add v0.4s, v1.4s, v2.4s` adds four pairs. AVX-512 supports 512-bit vectors. SVE and SVE2 allow vector lengths from 128 to 2,048 bits, so a loop can determine its step size at run time.

Now have several threads increment the same 32-bit atomic counter. If the caller discards the old value returned by `atomic_fetch_add(&counter, 1)`, x86-64 can do the increment in one instruction.

```asm
inc:
    lock incl counter(%rip)   # atomic increment, old value unused
    retq
```

For aligned accesses to ordinary write-back memory, operations with the `lock` prefix typically rely on cache coherence for atomicity. Armv8.0-A can use a load-exclusive/store-exclusive pair (LL/SC).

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

The `ldaxr` establishes a reservation. If another core writes to that location, even changing A to B and back to A, the `stlxr` fails and `cbnz` branches back to retry. That protection covers the interval between the exclusive instructions. The wider algorithm may still face an ABA problem. An exclusive store can also fail without a competing write. Armv8.1-A introduced LSE, including the `ldadd` family for atomic addition.

## 7. Why the x86 publisher needs no fence here

One thread publishes once. Another reads the result. Both globals start at zero. The example uses atomic built-ins supported by GCC and Clang.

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

If `consume` sees 1 in `ready`, can it still read the old value of `data`?

In this example it can’t. When the acquire load reads the 1 written by the release store, the earlier write of 42 is visible to the reader. Yet the x86-64 code for the publisher has no fence instruction at all.

```asm
publish:
    movl $42, data(%rip)
    movl $1,  ready(%rip)     # no extra fence
    retq
```

The reason is x86’s Total Store Order (TSO) memory model. For the ordinary write-back memory used here, other cores observe these two stores in program order, first to `data`, then to `ready`. An ordinary `movl` therefore suffices for this release store, with no extra fence. The release in the source still prevents the compiler from moving `data = 42` past publication of the flag.

AArch64 allows more reordering of ordinary loads and stores. A typical translation uses `stlr` to publish the flag and `ldar` to read it.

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

If both threads used plain C accesses to `ready` instead, those accesses would race. Even ten thousand runs returning 42 on x86 wouldn’t change the fact that C leaves the behavior undefined.

## 8. Why the same assembly runs at different speeds

Run the same `mul8` binary on two AArch64 processors. Follow `w8` down the listing. Each of the three `madd` instructions needs the preceding instruction’s result. How many cycles does each one wait? For that you need the manual for the particular core.

Could we clock it a little faster? That depends in part on how much extra voltage it takes. Hold switching activity, effective capacitance and frequency constant, and dynamic power scales roughly with voltage squared. Raising voltage by 10% adds about 21% to dynamic power. That’s before counting the cost of the higher frequency itself.

Arm licenses both processor cores and the architecture itself. A company can use a Cortex core or design its own compatible core, as Apple does. Designers choose how many instructions the front end can decode at once and how far ahead the processor can look for independent work while it waits.

## Conclusion

Go back to the listing in section five and change `0x12345678` to `0x5678`. The high 16 bits should now be zero, so we can cross out the AArch64 `movk`. The x86-64 instruction `movl $0x5678, %eax` still reserves four bytes for the immediate. Counting the return, that gives us six bytes on x86-64 and eight on AArch64. Changing one constant made the factor of two disappear.

Neither instruction count nor code size is equivalent to runtime performance. To compare two machines, you should test them on a real project. With the toolchain version and build options fixed, run multiple full builds on each machine and record the elapsed time and whole-system energy consumption. This is much more reliable than making a judgment based on the assembly of a single function.
