# The Bestie Backend

This document describes **how Bestie's own backend turns LIR into machine code**: how it chooses instructions, assigns registers, arranges loops, and places code, and how the quality of the result is measured.

`compiler-architecture.md` §4.4 says when it is used. It compiles `debug` builds first. Until its optimizing path (§4) is good enough, LLVM compiles `release` and `safe`. The requirements in this document are therefore the list of what has to be done before LLVM can go. §8 applies to both backends from the start.

---

## 1. Goals

1. **Fast code in `release`.** For ordinary code, as good as the best C compilers. That is a measured statement (§8), not a hope.
2. **Fast compilation in both paths.** The time grows in proportion to the size of the code. No step may take quadratic time in the size of a function (`platform.md`, pillar 1).
3. **Exact meaning.** An optimization never changes a result, a panic, or the order of what can be observed. That includes the last bit of a float.
4. **The same output every time.** The result depends only on the input, never on addresses, hash order, or the number of threads.
5. **Small.** One backend that a few people can understand, for a few architectures: x86-64 and ARM64 first, then RISC-V and the ARM microcontrollers.

---

## 2. What It Gets

LIR is the only input. Everything that depends on the language has been decided when it arrives: where objects lie, which calls are direct, which bounds checks remain, and what a function may assume about its arguments (`compiler-architecture.md` §5.1).

Each operation in LIR carries the facts that the backend may use:

| Fact | Used for |
| ---- | -------- |
| Which memory accesses cannot touch the same place (`codegen-advantages.md` §2.1) | Reordering, keeping values in registers, vectorizing |
| The range of an integer | Shorter instructions, no sign extension of an index, no test for zero before a division |
| The alignment of an address | Aligned and wider accesses |
| That a branch is rarely taken: `@cold`, `@unlikely`, a panic, an error path, or recorded profile data | Placing code (§4.5), saving registers |
| How a float operation must round | Always exactly as written (§5.2) |

A fact that is missing is never guessed. If the backend would need to know more, the fix is in the middle stage.

---

## 3. The Fast Path — `opt = "none"`

For `debug`. The aim is to be done quickly and to be easy to debug.

* One pass over each function, in the order of the code. Functions are compiled in parallel.
* Each instruction of LIR has a fixed translation. Constants are folded into operands, a comparison joins the branch that follows, and an address calculation joins the access that uses it.
* A value stays in a register within a straight piece of code. Every variable has a fixed place in the stack frame, so that the debugger can always show it (`spec/tools/tools.md` §5).
* No inlining, except `@inline`, and nothing is reordered.

Object placement is the same as in `release` (`spec/core/memory.md` §12), because it is done earlier. So a `debug` build has the same allocations.

---

## 4. The Optimizing Path — `opt = "speed"` and `"size"`

### 4.1 Order of the Work

1. Simplify, and remove what is computed twice or not used
2. Loops (§4.2), and vectorizing (§5)
3. Choose instructions (§4.3)
4. Order instructions for the CPU, within a straight piece of code
5. Assign registers (§4.4)
6. Place the code (§4.5), and write the function's start and end (§4.6)
7. A last look at neighbouring instructions

`"size"` runs the same steps with other choices: no unrolling, no aligned loops, and the shorter instruction where two do the same.

### 4.2 Loops

* What does not change in a loop is computed before it.
* An index that moves by a fixed step becomes a moving address where the CPU has no addressing mode for it. A loop counts down to zero when nothing else needs the counter.
* A loop is entered at its test and has one branch for each round, at the end.
* A small loop is unrolled when it makes the work of one round run in parallel: two to four times, never more than fits in the decoded-instruction cache.
* The start of a hot loop is aligned to 32 bytes on x86-64.

### 4.3 Choosing Instructions

The backend covers the operations of LIR with the cheapest set of instructions. The patterns are a table for each architecture, checked by tests (§8.1). At least these are required:

| Pattern | x86-64 | ARM64 |
| ------- | ------ | ----- |
| `base + index * size + offset` in an access | One addressing mode | One addressing mode, with a shifted index |
| Several fields next to each other | One wider load or store | `ldp` / `stp` |
| Division and remainder by a constant | Multiply and shift | The same |
| `x += 1` in memory | One instruction | Load, add, store |
| `a * k` for a small constant `k` | `lea`, shift | Shifted add |
| A short choice between two values that is hard to predict | `cmov` | `csel` |
| Rotate, count leading or trailing zeros, count bits, swap bytes | One instruction each, if the CPU level has it (§6) | One each |
| `x == 0`, `x < 0` after an operation | The flags of the operation | `cbz`, `tbz`, or the flags |
| `fma(a, b, c)` (`spec/lib/math.md`) | `vfmadd` | `fmadd` |
| `x is T` (`compiler-architecture.md` §12) | `sub`, `cmp`, one branch | The same |
| Error test after a call | `test` and one branch | `cbnz` |
| Addition with a trap on overflow (`+!`, and `safe`) | `add`, `jo` | `adds`, `b.vs` |

* **A short choice becomes `cmov` only when it is hard to predict.** A branch that is nearly always right is faster, since the CPU goes on without waiting for the condition. Without profile data, a branch is assumed to be predictable, unless it selects between two values that are already computed inside a loop.
* A value that is cheap to make again, such as a constant or an address, is made again instead of being saved on the stack.

### 4.4 Assigning Registers

* Values are given registers for as long as they are used, and one that has to give up its register does so where it costs least: outside loops, and on rarely taken paths.
* A value may be in different registers, or on the stack, in different parts of a function.
* A value that is passed to a call, or comes from one, is put in the right register from the start, so that no move is needed.
* **Registers are not saved for a rare path.** A panic, an error path, or a call to a `@cold` function saves what it needs itself, and the normal path pays nothing.
* The work is close to linear in the size of the function. A function that is too large for the full method, usually a generated one, gets the simpler one of §3 for its cold parts first.

### 4.5 Placing Code

* The path that is normally taken runs straight on, without a taken branch. Error handling, panics, and `@cold` code are at the end of the function, or in a separate section when the function is large.
* The code of all panics of one function is shared where the message is the same.
* With profile data, functions that call each other often are placed next to each other, and functions that never ran are put together at the end of the program.
* A `switch` with many dense cases becomes a table of offsets of 1, 2, or 4 bytes. One with few or scattered cases becomes a tree of comparisons, with the most likely one first when it is known. A `switch` that only selects constants becomes a table of those constants.

### 4.6 Calls

* The convention is in `codegen-advantages.md` §2.3.
* A function that calls no other one makes no stack frame when its values fit in registers.
* A path that returns early does not save registers that only the rest of the function needs.
* `return f(x)` becomes a jump when nothing is left to do after the call, and the arguments fit. It is an optimization and not a promise: code that relies on endless recursion should use a loop.

### 4.7 Copying and Filling Memory

* A copy or fill of known size up to 128 bytes is written out, with the widest moves that the CPU level has. Two moves may overlap: 13 bytes are two moves of 8.
* A larger one, or one of unknown size, calls the `memcpy` or `memset` of the toolchain (`spec/core/freestanding.md` §10.5).
* The compiler recognizes a loop that copies or fills, and treats it the same way.
* A store that is overwritten before anyone could read it is removed.

---

## 5. Vectorizing

### 5.1 What Is Done

A loop over an array, a `slice`, or an array-backed list uses vector instructions when all of this is known:

* The memory it writes does not overlap what it reads later (`codegen-advantages.md` §2.1). Where that is not known, the loop exists twice, and one comparison of the addresses before it chooses.
* No bounds check is left in it (`codegen-advantages.md` §2.7).
* The result is the same bit for bit.

It then has three parts: the vector loop, and a loop for the elements that are left, and nothing before it, because unaligned access is as fast as aligned access on current CPUs.

Neighbouring operations of the same kind in straight code, such as adding three or four fields, are joined in the same way.

It covers whole numbers of every width, conversions between widths, comparisons, choices between two values, minimum and maximum, searching for a value, and sums of integers where overflow wraps.

### 5.2 Floats

**A sum of floats is not vectorized automatically.** Adding in another order rounds differently, and the result would then depend on the width of the CPU's vectors. Bestie promises that it does not. The same goes for replacing `a * b + c` by one fused operation. Element-by-element work, such as `c[i] = a[i] * b[i]`, has no such problem and is vectorized.

C compilers do it only when they are told to ignore the rules, for the whole program (`-ffast-math`). In Bestie, the program says it in the place where it is meant, with `simd<T>[N]` (`spec/core/types.md` §5a), whose `sum()` has a fixed order.

### 5.3 `simd` Values

A `simd<T>[N]` (`spec/core/types.md` §5a) is not vectorized: it already says what to do. The backend has to translate it well:

* A value larger than a register is split into several. One smaller than a register uses a part of it, and the rest is never visible.
* An operation the CPU level does not have becomes the shortest sequence that gives the same bits. Only when there is none is it done element by element.
* **A mask** is in a mask register with AVX-512 and in a vector register elsewhere. `m.any()`, `m.firstTrue()`, and `m.toBits()` use `movmsk` or `ptest` on x86-64 and a narrowing shift on ARM64.
* `shuffle` uses the cheapest instruction for its positions, such as `unpcklps`, `zip1`, or `ext`, and a general one only as a last resort.
* `x.max(low).min(high).truncateTo<T>()` becomes a saturating pack where the bounds are those of `T`.
* **A loop with `loadPart` or `storePart`** is split like one with bounds checks (`codegen-advantages.md` §2.7). Every round but the last uses plain loads and stores. The last one uses a masked load where the CPU has one, and otherwise reads only the bytes that exist.

### 5.4 Freestanding Targets

With `simd-registers = false`, no vector register is used for anything (`spec/core/freestanding.md` §10.2).

---

## 6. CPU Levels

The backend uses every instruction that the target's `cpu` has, and none that it does not have (`spec/tools/package-manager.md` §4.2). It also takes from there what each instruction costs, how many run in parallel, and how wide the vectors should be.

| Level | Adds, among others |
| ----- | ------------------ |
| `x86-64` | SSE2: 16-byte vectors |
| `x86-64-v2` | SSE4.2, `popcnt` |
| `x86-64-v3` | AVX2: 32-byte vectors; `vfmadd`; `lzcnt`, `tzcnt`; `shlx` |
| `x86-64-v4` | AVX-512: 64-byte vectors, masks |
| `armv8-a` | NEON: 16-byte vectors |
| `armv8.2-a` | Atomic operations in one instruction |

With `x86-64-v4`, vectors of 32 bytes are still preferred for short loops, because some CPUs lower their clock rate for wider ones.

---

## 7. What It Never Does

* **It never treats a mistake as impossible** unless the language says so. Overflow wraps, a division by zero panics, and a loop without an end stays a loop. The language names the few exceptions: a false `@trusted assume`, a data race, a pointer used wrongly.
* **It never removes a check because the program "would be wrong anyway".** A check is removed when it is proved, and only then.
* **It never invents a write**, nor reads memory that the program might not be allowed to read (`spec/core/concurrency.md` §8.4).
* **It never adds an allocation, a lock, or a call to the operating system.**

---

## 8. How Quality Is Measured

"The most optimized code" means nothing unless it is checked. There are three kinds of tests, and they run for every change to the compiler, with both backends.

### 8.1 Tests of the Machine Code

A test is a small function together with what its machine code must look like, for each architecture and CPU level:

```bestie
// expect x86-64-v3: loop has no compare except the counter; loop uses ymm
// expect arm64:     loop has no compare except the counter; loop uses v.4s
fun addAll(xs: slice<var int32>, k: int32) {
    for (i in 0..xs.length) { xs[i] += k }
}
```

`dot` and `indexOf` from `spec/core/types.md` §5a are tests too: their main loops have full loads and no call.

A test names a property, such as "no call", "no load of the length in the loop", "no allocation", or "at most 6 instructions", and not the exact text, so that a better result does not fail. **Every claim in `codegen-advantages.md` that is an obligation or a guarantee has at least one such test**, and so has every row in §4.3.

Layout is tested the same way: `sizeOf`, `strideOf`, and `offsetOf` for every example in `spec/core/memory-layout.md`.

### 8.2 Benchmarks Against C

The benchmark suite has small kernels (sorting, hashing, parsing, matrix, string search) and whole programs (a JSON parser, a compression library, a key-value store, an HTTP server, an interpreter). Each one exists in Bestie, in ordinary C, and in C optimized by hand.

* All are compiled for the same CPU level, by current versions of Clang and GCC at `-O3`, and run on the same machine.
* The results show time, peak memory, and size of the binary, with the spread over many runs. They are published with the source and the exact commands, **including those that Bestie loses**.
* A change that makes any benchmark more than 3% slower, beyond what is noise, is not merged without a stated reason.

The same suite decides when LLVM is no longer needed (`compiler-architecture.md` §4.4).

### 8.3 Correctness and Compile Time

* Every compiler test runs with both backends and at every `opt`, and the output must be the same.
* A generator writes random programs that have one defined result, and their output is compared between the backends and between `none` and `speed`.
* The time and memory needed to compile the suite are recorded like any other benchmark, with the same limit of 3%.

---

## 9. Order of the Work

1. The tests and benchmarks of §8, with LLVM as the only backend
2. The fast path for x86-64 and ARM64
3. The optimizing path without §5: instructions, registers, placement
4. Loops and vectorizing
5. The other architectures

The first step comes first on purpose. It shows how good Bestie's own optimizations are before there is a backend of its own, and it gives that backend a target.
