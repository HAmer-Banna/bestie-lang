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

If code reaches IR generation, it is already:

* Memory-safe
* Ownership-correct
* Race-free by construction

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
* Tooling (linters, formatters)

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

* Stack vs heap placement
* Move semantics
* Destructor ordering
* Escape analysis
* Thread-boundary enforcement

If MIR is correct, memory safety is guaranteed.

---

### 4.3 LIR — Lowered IR

LIR is close to machine-level execution.

Characteristics:

* Concrete data layouts
* Resolved dispatch (static or virtual)
* Explicit calling conventions
* Platform-aware lowering

LIR is designed to map cleanly to:

* LLVM
* Or a future Bestie-native backend

---

## 5. Optimization Strategy

Bestie favors **predictable optimizations** over speculative ones.

### 5.1 Compile-Time Resolution First

Preferred optimizations:

* Inlining (guided by annotations and heuristics)
* Monomorphization
* Dead code elimination
* Escape elimination
* Constant folding
* Loop unrolling (explicit or provable)

Avoided:

* Runtime speculation
* Profile-guided surprises
* Hidden allocations

---

### 5.2 Whole-Program Optimization

Because Bestie:

* Uses static linking
* Has no dynamic class loading
* Has explicit module boundaries

The compiler can perform:

* Cross-module inlining
* Global dead code elimination
* Data layout optimization
* A private calling convention for functions no foreign code can call

### 5.3 Where Bestie Beats C

The language rules that let this compiler generate faster code and smaller data than a C compiler — no-alias facts, the private calling convention, tagged pointers, and the proposals that follow from them — are collected in `codegen-advantages.md`.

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
* Used for dynamic dispatch decisions

---

## 8. Runtime Architecture

Bestie has a **minimal runtime**.

### Runtime Responsibilities:

* OS thread startup (`thread`)
* Panic handling (should be unreachable in correct code)
* Foreign boundary glue

Fiber scheduling and channel coordination live in `bestie.lib.concurrency` and are linked only when that library is used.

### Runtime Does NOT:

* Manage memory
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

A small change should never trigger a full rebuild.

---

## 10. Tooling Integration

The compiler exposes **structured internal APIs** for tools.

Supported tools:

* Formatter
* Linter
* Language server (LSP)
* Debugger
* Static analyzers

Tools operate on:

* AST
* HIR
* Metadata

Not on fragile text parsing.

---

## 11. Foreign Code Integration

Foreign code is handled outside the core language.

* Implemented via `api.foreign`
* Explicit ABI boundaries
* Explicit ownership contracts
* No `unsafe` keyword in the language

Foreign code is **contained**, not viral.

---

## 12. Layout Compaction (Compiler Obligation)

This is the object-file side of `lang.md` §6.2–6.3 and `spec/core/memory-layout.md`, which specifies the layout rules. The language contract is: the compiler uses the minimum valid representation — including field reordering to kill alignment padding. Programmers do not opt in. There is no `@layout(stable)` / `@stable` in core. C declaration-order ABI is `bestie.api.foreign` (`@repr(C)`).

### Range constraints as facts

A value of a type `as T in lo..=hi` is checked **once**, at construction (`try (x as Score)` or a `const` that is in range). After that:

* No repeated range checks at use sites
* An index whose range is a subset of a collection's index space emits no bounds check
* Unused bit patterns of the underlying type are niches for enum tags (a `Score` in `0..=100` can carry `Win`/`Lose`/`Draw` in the leftover patterns with no extra tag word)
* Arithmetic the compiler can prove stays in range emits no overflow branch
* Struct fields may store a smaller machine width than the declared ABI type when the range fits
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
| `own T` / `ptr<T>` / `fn` / non-null heap address | non-zero | zero address (internal only — not a language `null`) |
| `uint8 in 0..=200` | `0..=200` | 201–255 |

The compiler assigns niches greedily: the inline field with the fewest niche values is used first, searching recursively through embedded value types. `bool` is 1 byte, not bit-packed (RMW cost). Consecutive `bool` fields are grouped by field reordering. Padding is never a niche (`spec/core/memory-layout.md` §11).

### Type word and descriptors

Implements `spec/core/memory-layout.md` §7. Every Bestie program is closed at link time (no subtypes are loaded at run time), so all type descriptors live in one read-only **descriptor section** of the linked image.

* **Encoding.** The 4-byte type word is the offset of the class's descriptor from the start of the descriptor section, emitted as a section-relative relocation and resolved by the linker. Dispatch materializes the section base as an instruction-pointer-relative constant and adds the type word — one add more than a full vtable pointer, 4 bytes less per object. On 32-bit targets the same offset encoding is used.
* **Descriptor.** One per concrete class; abstract classes get none.

  | Entry | Used by |
  | ----- | ------- |
  | `id: uint32` | `is` — the class's pre-order number in its hierarchy |
  | `size: uint32` | Sized deallocation through a base type |
  | `deinit` entry | `free()` / `freeDeep()` through a base type — runs the most-derived chain |
  | virtual slots | One per `virtual` method: inherited slots first in the parent's order, then the subclass's new methods |

* **`is`.** The linker numbers each hierarchy in pre-order, so every subtree is a contiguous id range. `x is T` lowers to `lo(T) <= desc.id <= hi(T)`: one load and two comparisons at any depth.
* **Devirtualization.** Whole-program analysis (§5.2) turns a `virtual` method with one reachable implementation, or a call site with one possible receiver class, into a direct call.

### Sealed tags

Implements `memory-layout.md` §8. Dispatch lowers to a `switch` on the tag with direct calls. Freeing through a sealed base reads `sizeOf` from a compile-time table indexed by tag, and `deinit` is a `switch` on the tag. Tags are numbered in pre-order of the permit tree, so `is` on a nested sealed subtree is a range check.

### Sized deallocation

Implements `memory-layout.md` §10. The size passed to the allocator on every free:

| What is freed | Size source |
| ------------- | ----------- |
| Object whose concrete type is static | `sizeOf(T)` constant |
| Object freed through a `virtual` base | descriptor `size` |
| Object freed through a sealed base | tag → size table |
| Collection buffer | `capacity * strideOf(T)` from the collection's stored capacity |

The default allocator is size-classed: each class is a run of equal-sized slots, so objects of one size class sit contiguously (cache and TLB locality) and a slot carries no header. A 12-byte object occupies a 16-byte slot, where a general-purpose `malloc` would spend 32.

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

Compiler components are versioned alongside:

```
bestie <lang>.<core>.<lib>.<api>
```

Rules:

* Compiler upgrades preserve source compatibility when possible
* IR formats may evolve internally
* Public behavior is stable within major versions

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
