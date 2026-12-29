# Compiler Architecture

This document describes the **high-level architecture** of the Bestie compiler.

The compiler is designed to be:

* **Fast**
* **Deterministic**
* **Modular**
* **Optimized by construction**
* **Friendly to tooling and contributors**

Bestie’s compiler architecture reflects the same philosophy as the language itself:
**explicit, predictable, and engineered for the long term**.

---

## 1. Design Goals

The compiler exists to satisfy the following non-negotiable goals:

1. **Native-quality performance**
2. **Fast compilation times**
3. **Compile-time enforcement of safety rules**
4. **Whole-program optimization**
5. **Incremental and scalable builds**
6. **Clear separation of concerns**
7. **Tooling-first design**

The compiler is not a monolith.
It is a **pipeline of well-defined stages**, each with a narrow responsibility.

---

## 2. Compilation Model Overview

Bestie is an **Ahead-of-Time (AOT) compiled language**.

There is:

* No bytecode
* No virtual machine
* No runtime class loading
* No reflection-driven execution

### High-Level Pipeline

```
.bst source files
      ↓
Frontend (syntax + semantics)
      ↓
HIR (High-Level IR)
      ↓
MIR (Memory-Aware IR)
      ↓
LIR (Lowered IR)
      ↓
Backend (Bestie's own, or LLVM — §4.4)
      ↓
Object files (.o)
      ↓
Bestie-aware linker
      ↓
Native executable / library
```

Every stage is deterministic and reproducible.

---

## 3. Frontend

The frontend is responsible for **language correctness**, not optimization.

### 3.1 Responsibilities

The frontend performs:

* Lexing and parsing
* AST construction
* Name resolution
* Type checking
* Ownership and lifetime validation
* Visibility and module boundary enforcement
* Protocol conformance checks
* Compile-time annotation processing

All **language errors** are detected here.

If code reaches IR generation, the compiler has checked what the language promises to check (`spec/core/memory.md` §13):

* Every `own` value is discharged exactly once and not used afterwards
* No view outlives its source
* Nothing is written that a `val`, a `const`, or an `immutable` type protects
* Threads share an object only through an explicit `ptr<T>` or a type made for it

What a `ptr<T>` points at, and which thread uses it when, is the programmer's to uphold. No later stage may assume more than this list.

---

## 4. Intermediate Representations (IR)

Bestie uses **multiple IR layers**, each with a specific purpose.

This avoids the complexity and opacity found in monolithic IR designs.

---

### 4.1 HIR — High-Level IR

HIR is close to the source language.

Characteristics:

* Explicit types
* Explicit ownership (`own`, `ref`, `ptr`)
* Fully resolved generics
* No syntactic sugar
* Clear control flow

HIR preserves **developer intent** and is ideal for:

* Semantic validation
* High-level optimizations
* Tooling (the language server, documentation)

---

### 4.2 MIR — Memory-Aware IR

MIR is where Bestie’s core strength appears.

MIR makes:

* Allocation
* Deallocation
* Ownership transfer
* Lifetime boundaries

**explicit and verifiable**.

Responsibilities:

* Object placement: inside the owner, on the stack, or on the heap (`spec/core/memory.md` §12)
* Move semantics
* The order in which fields are dropped
* The facts recorded about each function (`codegen-advantages.md` §2.2)
* The optimizations of §5.1

---

### 4.3 LIR — Lowered IR

LIR is close to machine-level execution.

Characteristics:

* Concrete data layouts
* Resolved dispatch (static or virtual)
* Explicit calling conventions
* Platform-aware lowering

LIR belongs to Bestie and is the only input of a backend. It says everything the backend may rely on, so a backend never needs to look at an earlier stage.

---

### 4.4 Backends

A backend turns LIR into machine code: it chooses instructions, assigns registers, and orders the code. How Bestie's own backend does that is in `backend.md`. **The goal is one backend, Bestie's own.** Until its code is as fast as LLVM's, LLVM compiles optimized builds.

**Bestie's own optimizations come first.** Layout, object placement, aliasing facts, devirtualization, and the removal of bounds checks happen before a backend runs. They follow from the language, LLVM could not do them, and they stay when LLVM goes.

#### The stages

| Stage | `opt = "none"` (`debug`) | `opt = "speed"` or `"size"` (`release`, `safe`) |
| ----- | ------------------------ | ----------------------------------------------- |
| 1. A working language | LLVM | LLVM |
| 2. Fast `debug` builds | Bestie | LLVM |
| 3. The goal | Bestie | Bestie |

`opt` is the profile setting of `spec/tools/package-manager.md` §4.7.

* **Stage 2 starts with `debug`** because compile time matters more there than the speed of the code. The new backend is therefore useful long before it can compete.
* **Stage 3 is reached for each architecture by itself**, when Bestie's code is on average within 5% of LLVM's on the project's benchmarks, and in none of them more than 15% slower. x86-64 and ARM64 come first.
* When every supported architecture has reached stage 3, LLVM is removed.

#### How LLVM is used

* **As a separate program.** `bestiec` writes LLVM's text format and starts LLVM on it. The compiler itself stays plain C, and later Bestie, and is never linked with LLVM. Removing it means deleting one translator.
* **As a part of the toolchain.** Each toolchain contains one exact LLVM version and never uses one it finds on the machine. Builds stay reproducible, and LLVM changes only when the toolchain does.
* **With Bestie's meaning, not C's.** LLVM is told only what the language guarantees:

  | In Bestie | So LLVM is not told |
  | --------- | ------------------- |
  | Integer overflow wraps in `release` (`spec/core/lang.md` §22) | That overflow cannot happen |
  | A pointer is only an address (`spec/core/memory.md` §8.7) | That pointers made in different ways cannot meet |
  | Memory may be read through another type with `cast` or a `union` (`spec/core/memory.md` §8.8) | That different types never share memory |
  | Float results do not depend on the target (`spec/core/types.md` §2.4) | That it may reorder or merge float operations |

#### Rules that keep LLVM temporary

1. **The language specification never depends on it.** No rule of core, lib, or api exists because LLVM needs it, or is missing because LLVM cannot do it.
2. **A program behaves the same with both backends.** Every compiler test runs with each of them. A difference is a bug in the compiler.
3. **One build uses one backend** for all Bestie code, so the two never have to agree on anything inside a program.
4. **There is no setting to choose one.** The profile decides. Users who never saw the name LLVM notice only that a later toolchain compiles faster.

---

## 5. Optimization Strategy

Bestie favors **predictable optimizations** over speculative ones.

### 5.1 What Happens Before the Backend

These optimizations need facts that only Bestie has, so they work on MIR, before any backend runs:

* Object placement (`spec/core/memory.md` §12)
* Monomorphization, with one copy for instances that are the same (`codegen-advantages.md` §2.8)
* Inlining, guided by size, by `@inline` and `@noInline`, and by recorded profile data
* Direct calls in place of `virtual` ones
* Constant folding and removal of code that cannot run
* Keeping values in registers across writes that cannot change them, and moving them out of loops
* Removing bounds checks and range checks, and taking them out of loops

Everything about instructions, registers, and the order of code is the backend's (`backend.md`).

**No surprises.** The compiler does not guess at run time: there is no code that rewrites itself and no allocation that the source does not show. **Recorded profile data is an input like the source** (`spec/tools/package-manager.md` §4.7). It is a file in the project, so the same file gives the same program. It decides what is inlined and where code is placed, never what a program does or how its data is laid out.

---

### 5.2 Modules and the Whole Program

Modules are compiled separately and cached. The program is also closed: when it is linked, all its code is known. Each optimization belongs to one of two steps:

| Step | Sees | Does |
| ---- | ---- | ---- |
| **Compiling a module**, in every build | The module's source, and the interface of the modules it depends on: declarations, recorded facts (`codegen-advantages.md` §2.2), and the bodies of small and generic functions | Everything in §5.1, with these facts |
| **The final step**, when the profile has `lto = true` | All modules together | What needs all callers or all subclasses: direct calls in `public` hierarchies, fitting functions to their callers, facts about `public` fields, inlining of larger functions, merging of identical code, removal of unused code across modules |

* **Facts flow in one direction.** Modules have no cycles, so when a module is compiled, everything it uses has been compiled already. Most of what C needs link-time optimization for is therefore available without it.
* **The final step is on in `release` and `safe` and off in `debug`.** It works on the modules in parallel and reads summaries of them first, so that only the functions it changes are compiled again.
* **Unused functions and data are removed in every build**, by the linker.

### 5.3 Where Bestie Beats C

The language rules that let this compiler generate faster code and smaller data than a C compiler — what a write cannot change, the private calling convention, tagged pointers, objects without an allocation, and the proposals that follow from them — are collected in `codegen-advantages.md`.

---

## 6. Linking Model

Bestie uses a **static, language-aware linker**.

### Key Characteristics

* Symbol resolution at build time
* Explicit exports via `module.toml`
* No runtime symbol discovery
* Stable ABI boundaries

The linker understands:

* Ownership contracts
* Visibility rules
* Protocol dispatch tables
* Open vs closed class layouts

This is **not** a raw C linker pipeline. The Bestie linker combines all Bestie code first. The target's platform linker then adds C objects and system libraries and applies a linker script, where there are any (`spec/tools/package-manager.md` §6.1).

---

## 7. Metadata Handling

Bestie generates metadata for **compile-time and tooling use only**.

### Metadata Includes:

* Type layouts
* Method tables
* Protocol implementations
* Ownership rules
* Annotations
* Source mappings

### Metadata Is:

* Stored in object files
* Available to the linker
* Used by debuggers and IDEs

### Metadata Is NOT:

* Accessible at runtime
* Used for reflection

The one part that reaches the running program is the descriptor of a `virtual` class: its size, its `deinit`, and its virtual methods (§12).

---

## 8. Runtime Architecture

Bestie has a **minimal runtime**.

### Runtime Responsibilities:

* Program start and OS thread startup (`thread`)
* Panic handling
* Foreign boundary glue

Everything else is ordinary library code and is linked only when it is used: the default allocator (`spec/lib/allocators.md` §4a.4), and fiber scheduling and channels in `bestie.lib.concurrency`.

### Runtime Does NOT:

* Decide when memory is freed
* Track objects
* Load code dynamically
* Perform GC
* Interpret metadata

The runtime exists to support execution — not to control it.

---

## 9. Incremental Compilation

The compiler is designed for **fast iteration**.

Features:

* Module-level caching
* IR reuse
* Dependency-aware recompilation
* Stable hashing of inputs

A module is compiled again when its source changes, or the interface of a module it uses (§5.2). The interface includes the facts recorded about its functions, so a change inside a function reaches other modules only if it changes one of them, or if the body itself is offered to them (`spec/tools/package-manager.md` §6.1).

A small change should never trigger a full rebuild.

---

## 10. Tooling Integration

The compiler exposes **structured internal APIs** for tools.

Supported tools:

* Formatter
* Language server (LSP)
* Documentation generator
* Debugger

Tools operate on:

* AST
* HIR
* Metadata

Not on fragile text parsing.

---

## 11. Foreign Code Integration

Foreign code is handled outside the core language.

* Declared with `foreign`, and supported by `bestie.api.foreign`
* Explicit ABI boundaries
* Explicit ownership contracts
* No `unsafe` keyword in the language

Foreign code is **contained**, not viral.

---

## 12. Layout Compaction (Compiler Obligation)

This is the object-file side of `lang.md` §6.2–6.3 and `spec/core/memory-layout.md`, which specifies the layout rules. The language contract is: the compiler uses the compact representation that those rules give — including field reordering to remove alignment padding. Programmers do not opt in. There is no `@layout(stable)` / `@stable` in core. C declaration-order ABI is `bestie.api.foreign` (`@repr(C)`).

### Range constraints as facts

A value of a type `as T in lo..=hi` is checked **once**, at construction (`try (x as Score)` or a `const` that is in range). After that:

* No repeated range checks at use sites
* An index whose range is a subset of a collection's index space emits no bounds check
* Unused bit patterns of the underlying type are niches for enum tags (a `Score` in `0..=100` can carry `Win`/`Lose`/`Draw` in the leftover patterns with no extra tag word)
* Arithmetic the compiler can prove stays in range emits no overflow branch
* In memory, the type takes the narrowest width that holds the range, everywhere alike (`spec/core/memory-layout.md` §4.3)
* A `float64 in 0.0..=1.0` is finite; NaN/Inf guards can be skipped

### Enum discriminant sizing

| Variant count | Discriminant storage | Bytes |
| ------------- | -------------------- | ----- |
| 2             | `uint1` (stored as `uint8`) | 1 |
| 3 – 256       | `uint8`              | 1     |
| 257 – 65 536  | `uint16`             | 2     |
| 65 537+       | `uint32`             | 4     |

### Niches (discriminant-free enums)

Invalid bit patterns of a payload encode the tag. No annotation.

| Type | Valid patterns | Niches |
| ---- | -------------- | ------ |
| `bool` | `0`, `1` | 2–255 |
| `char` | Unicode scalars | surrogates and out-of-range |
| `own T` / `ref T` / `ptr<T>` / `fn` / the base of a `str` or `slice<T>` | non-zero | zero address (internal only — not a language `null`) |
| `own T` of a class | multiples of 8 on 64-bit targets | the low 3 bits |
| `uint8 in 0..=200` | `0..=200` | 201–255 |

The compiler searches the inline fields, recursively through embedded value types. Of the fields that have **enough** niche values, it uses the one that is cheapest to test: first one of a whole register's width or a byte, then the one with the lowest offset. The test for a variant is then one comparison. `bool` is 1 byte, not bit-packed (RMW cost). Consecutive `bool` fields are grouped by field reordering. Padding is never a niche (`spec/core/memory-layout.md` §11).

### Type word and descriptors

Implements `spec/core/memory-layout.md` §7. Every Bestie program is closed at link time (no subtypes are loaded at run time), so all type descriptors live in one read-only **descriptor section** of the linked image.

* **Encoding.** The 4-byte type word is the offset of the class's descriptor from the start of the descriptor section, emitted as a section-relative relocation and resolved by the linker. Dispatch materializes the section base as an instruction-pointer-relative constant and adds the type word — one add more than a full vtable pointer, 4 bytes less per object. On 32-bit targets the same offset encoding is used.
* **Descriptor.** One per concrete class; abstract classes get none.

  | Entry | Used by |
  | ----- | ------- |
  | `size: uint32` | Sized deallocation through a base type |
  | `deinit` entry | `free()` / `freeDeep()` through a base type — runs the most-derived chain |
  | virtual slots | One per `virtual` method: inherited slots first in the parent's order, then the subclass's new methods |

* **`is`.** The linker places the descriptors of each hierarchy in pre-order, so the type words of every subtree are one contiguous range. `x is T` compares the type word itself with that range: subtract the first, compare with the length, one branch. The descriptor is not read, at any depth.
* **Devirtualization.** The final step (§5.2) turns a `virtual` method with one reachable implementation, or a call site with one possible receiver class, into a direct call.

### Closed hierarchies

Implements `memory-layout.md` §8, for sealed hierarchies and for those that stay in their module. Dispatch lowers to a `switch` on the tag with direct calls. Where a method has many different implementations, the tag indexes a table of code addresses instead. Freeing through such a base reads `sizeOf` from a compile-time table indexed by tag, and `deinit` is a `switch` on the tag. Tags are numbered in pre-order of the hierarchy, so `is` on any subtree is a range check.

### Sized deallocation

Implements `memory-layout.md` §10. The size passed to the allocator on every free:

| What is freed | Size source |
| ------------- | ----------- |
| Object whose concrete type is static | `sizeOf(T)` constant |
| Object freed through a `virtual` base | descriptor `size` |
| Object freed through the base of a closed hierarchy | tag → size table |
| Object placed inside its owner or on the stack | nothing is freed; only `deinit` and field drops run |
| Collection buffer | `capacity * strideOf(T)` from the collection's stored capacity |

The default allocator is specified in `spec/lib/allocators.md` §4a.4. Where the size is a constant, the compiler computes the size class itself and expands `new` and `free` in place: taking a slot from the thread's own list is a few instructions, with no call. A 12-byte object occupies a 16-byte slot, where the `malloc` of glibc spends 32.

---

## 12a. `const` Collections (Compiler Obligation)

`lib/collections.md` §5.2 permits `const Set<T>` and `const Map<K,V>` from a literal. That is a **code-generation obligation**, not an annotation, and it is materially heavier than `const array<T>`:

| Form | What the compiler emits |
| ---- | ----------------------- |
| `const array<T>[] = {…}` | The elements, contiguously, in `.rodata`. Trivial. |
| `const Set<T> = {…}` | A complete lookup structure in `.rodata` |
| `const Map<K,V> = {…}` | The same, plus the value array |

Requirements:

* The key type's `hash()` (cited — `lang.md` §27) must be `@pure` and compile-time evaluable for the literal's keys. A key type whose `hash()` is not compile-time evaluable makes the collection ineligible for `const`, and that is a compile-time error naming the key type — never a silent downgrade to a runtime-built collection.
* The emitted structure is **built at compile time**: the compiler computes the placement itself and writes the finished buckets or nodes into `.rodata`. Nothing is constructed at startup, consistent with the guarantee that a Bestie binary runs no initialization code (`oop.md` §13.1).
* Because the structure is frozen into the object file, the **representation of a `const` collection is fixed at build time**. Changing the default representation of `Map<K,V>` in a later lib release changes what a recompile emits, but never what an already-built binary contains.
* The compiler is free to choose a placement strategy the runtime form does not use — perfect hashing is the obvious one, since the key set is fully known and never grows. The observable semantics (lookup result, iteration order where the variation defines one) must match the runtime form exactly.

Duplicate keys or elements in the literal are rejected at compile time (`collections.md` §5.1), so the emitted structure never needs a collision path for cases the source already ruled out.

---

## 13. Versioning and Stability

The compiler is part of the toolchain and has the toolchain's version (`platform.md` §6).

Rules:

* A program that compiles with one version compiles with every later one of the same major version
* IR formats, layouts, and the calling convention may change with every version, because everything is compiled from source

---

## 14. Summary

The Bestie compiler is:

* Modular
* Predictable
* Optimized by design
* Friendly to contributors
* Built for decades, not trends

It treats:

* Performance as a feature
* Safety as a requirement
* Tooling as a first-class concern

The compiler is not an implementation detail —
it is **part of Bestie’s identity**.
