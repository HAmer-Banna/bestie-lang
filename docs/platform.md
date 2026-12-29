# Bestie Language — Platform

This document is the **language constitution**: locked compiler pillars, then the layering, versioning, and build rules that keep those pillars from being broken.

Identity lives in `README.md`. Specs live under `docs/spec/`. This file is the contract between them.

---

## Locked pillars

These pillars are **non-negotiable**. A change that violates them is a design regression, regardless of feature demand.

### 1 — Compilation speed is a first-class requirement

Fast builds are a hard constraint, not an optimization target. The compiler must stay usable in large monorepos, CI, and tight edit-compile loops. Compile times should scale linearly with code size whenever possible.

Rejected when they would blow this: whole-program global inference, Rust-style lifetime solvers, C++ template explosion, combinatorially expanding macros, hidden multi-phase resolution.

If a feature significantly degrades compilation speed, it is **rejected** — even if it is expressive.

### 2 — Compiler engineering is part of the language contract

Bestie is designed *with* the compiler. Semantics must be predictable, analyzable, and optimizable. Aggressive but safe transformations are expected.

Explicit ownership, no hidden allocation, no null, and a sealed core exist so the optimizer has a stable contract.

If a feature cannot be reliably optimized, it does **not belong in core**.

### 3 — Memory layout is a strategic advantage

Bestie guarantees predictable, cache-friendly layout: minimal headers, tight packing, reduced pointer chasing. The programmer expresses structure; the compiler chooses layout within semantic guarantees.

The compiler may reorder, inline, flatten, and compact **when observable behavior is preserved**. Layout optimization is always on, transparent, and forward-compatible.

### 4 — Machine code quality matters

Native code quality is a core engineering job: backend improvement, PGO, architecture-aware lowering, scheduling, cache-friendly codegen — without changing program semantics.

### Invariants these pillars require

- No hidden allocation in core semantics
- Static dispatch by default
- No runtime reflection
- `own` accounting at compile time; `ptr` / FFI / manual `free` remain explicit in source
- Predictable object layout
- Explicit concurrency (`thread` in core)

### What they reject

Novel syntax, paradigm purity, academic experiments, trend-driven features, and hidden runtime abstractions do **not** override these pillars.

Bestie is a deterministic, compiler-driven native language that also supports high-performance backends. It is not scripting-first, not a research language, not macro-driven, and not runtime-centered.

**Compile fast. Optimize hard. Layout that is known. Code that is good. Everything else is secondary.**

---

## Layers

Bestie is structured in layers. **The language is the layers together**, not core alone:

```

core → lib → api

```

| Layer | Role | Change appetite |
| ----- | ---- | --------------- |
| **Core** | Language **structure**: `class`, `fun`, `if`, `own`/`ref`/`ptr`, `thread`, syntax `T ?` / `T ! E` | Almost never. A break here is a language break. |
| **Lib** | **Helpers** still in the language: collections, `Iterable`/`Comparable`, `map`/`filter`/`fold`, fibers | Conservative, but allowed to evolve |
| **Api** | **Talking to the outside**: OS, files, console, HTTP, FFI, MMIO | Allowed to evolve with platforms |

Layers are ordered by **change appetite**, not by dependency direction: core may name a lib or api type, but core alone defines what its own syntax *means* (see §12). A higher layer does not redefine a lower-layer name. If a helper in lib and a type in api would collide, **lib wins**; api picks another name.

**Frameworks are not a layer.** Core is for primitives, lib for helpers, api for the outside world. A web framework, a DI container, or a scheduler is a matter of taste, so it is a package that users write and choose (§4).

This split exists so Bestie does not repeat Java module headaches, Python 2→3, or JavaScript `==` vs `===`. Core stays small so it can stay stable. Lib is not "outside the language."

### Deciding the Layer — Core or Lib

Both layers are always available, on every target: a freestanding kernel gets core and lib (`core/freestanding.md` §2). The difference is not who may use a feature, but **what the compiler must understand**:

* **Core** is what the compiler must understand to compile a program: syntax, type layout, code generation, the ABI, the memory model. It needs no import and is nearly sealed.
* **Lib** is what can be written in Bestie on top of core. It needs an import and may still evolve.
* **How often a feature is used** decides only the cases where either layer could hold it — and then frequent, foundational features lean to core.

So a rarely used feature can be core, and a common one can be lib. `asm` is rare but core, because only the compiler can parse it and honor its clobbers; `List<T>` is everywhere but lib, because it is written in Bestie.

The low-level features, placed by that rule:

| Feature | Layer | Why |
| ------- | ----- | --- |
| `ptr<T>`, `.address()`, `sizeOf` / `alignOf` / `strideOf` / `offsetOf` | Core | Layout and code generation |
| `Type.new()`, `own`, `free` | Core | Ownership semantics |
| `asm` | Core | Parsed by the compiler, which must know its operands and clobbers (`freestanding.md` §4) |
| `union`, `bitfield` | Core | Type-declaration forms with their own layout (`freestanding.md` §7) |
| `global<T>`, `export(interrupt)` / `export(naked)`, `@section` | Core | Storage placement, ABI, and linker control |
| Memory ordering | Core | Constrains the optimizer and the CPU (`core/concurrency.md` §8.3) |
| `Atomic<T>`, `Isolated<T>`, `Aligned<T, A>` | Lib | Types built on core |
| `GlobalAllocator` | Lib | Cited by core, so its name and shape are frozen (§12) |
| Typed allocation — `create`, `destroy`, `createSlice`, `destroySlice` | Lib | Methods on `GlobalAllocator` (`lib/allocators.md` §4a.1.1) |
| `heap` — the program's allocator | Lib | A zero-sized forwarder to the registered or default allocator (`lib/allocators.md` §4a.3) |
| `Arena`, `FixedBuffer`, `Debug` | Lib | Allocation strategies |
| MMIO, volatile, barriers | Api (`bestie.api.memory`) | Device access, supplied by the platform; available freestanding |

Each layer has **different stability, responsibility, and evolution rules**.

---

## 1. Core Language (`core`)

**Components included:**
`lang.md`, `grammar.md`, `types.md`, `fp.md`, `oop.md`, `memory.md`, `memory-layout.md`, `absence.md`, `immutability.md`, `constants.md`, `modules-and-packaging.md`, `exceptions.md`, `concurrency.md`, `annotations.md`, `metaprogramming.md`, `freestanding.md`.

### Properties

- Nearly sealed — changes allowed only for:
  - Critical bug fixes
  - Safety guarantees
  - Major performance-preserving improvements
- No imports required
- Keywords and core built-in type names are lowercase (`int`, `float`, `fun`, `str`, `ptr`, `thread`); naming conventions for every layer are in `core/lang.md` §3.1.3a
- Core is **built-in and always available**
- Defines **semantic guarantees** (memory, ownership, layout, concurrency)
- Safe-by-default semantics for ownership-validated (`own`) paths; `ref` is a stored non-owning slot, not a borrow checker
- Explicit unsafe boundaries (`ptr`, FFI, manual `free`) remain visible in source

### Stability Target

**≈ 98% sealed**

Core is the foundation and must remain stable for decades.

---

## 2. Library (`lib`)

Provides **high-level utilities** without system dependency.

### Libraries

- `algorithms` — sorting, searching, utilities
- `allocators` — Arena, FixedBuffer, Debug
- `collections` — list, set, map, deque, PriorityQueue
- `functional` — map, filter, fold, composition, lazy and infinite sequences (`Sequence<T>`)
- `math` — numeric operations, matrices, linear algebra, big integers (`WideInt<BITS>`, `BigInt`), exact decimals (`Decimal64`, `Decimal128`)
- `datetime` — date/time
- `format` — formatting and templates
- `strings` — parsing, search, split, trim, case conversion
- `regex` — linear-time regular expressions, compiled at compile time when constant
- `cli` — command-line arguments and help text
- `test` — `@Test` functions and assertions, run by `bestie test`
- `concurrency` — fibers, channels, atomics, locks, task groups, fork/join worker pools, streams (built on core `thread`)
- `utils` — `Iterator`/`Iterable`, `Equable`/`Comparable`/`Hashable`, the operator protocols, `StringBuilder`, copy helpers


### Properties

- Closed but not sealed
- Evolves conservatively
- Purely library-level (no OS/file/network runtime). `concurrency` may include a fiber scheduler, linked only when `Fiber` is used.
- Every type is PascalCase (`List<T>`, `Map<K,V>`, `Atomic<T>`, `Fiber`, `StringBuilder`, `Date`) — it needs an import, and the case says so (`core/lang.md` §3.1.3a)
- Requires `import`
- Imported via:

```

import bestie.lib.<library>

```

### Stability Target

**≈ 80% stable**

---

## 3. API (`api`)

Provides **system-level and external interaction**.

### APIs

- `io` — console, streams, text, buffering
- `fs` — files, directories, paths, file mapping
- `network` — addresses, name resolution, TCP, UDP
- `http` — HTTP/1.1 and HTTP/2 over any stream
- `db` — protocols that database drivers implement
- `ipc` — pipes, local sockets, shared memory, semaphores
- `os` — processes, signals, clocks, environment, entropy
- `memory` — device registers (MMIO), volatile access, device barriers
- `foreign` — FFI / native interop

### Properties

- Stable but allowed to evolve
- Every type is PascalCase (`File`, `TcpSocket`, `MmioRegion<T>`), as in lib
- Requires `import`
- Imported via:

```

import bestie.api.<api>

```

- Version must match compiler compatibility
- No runtime framework behavior
- Performance-oriented

### Stability Target

**≈ 60% stable**

---

## 4. Frameworks Are Packages

Bestie ships no framework. **We encourage users to build and publish their own libraries and frameworks** — a Ktor- or Spring-style web framework, an ORM, a DI container, a scheduler, serializers, validation, a register-map generator for a driver. The language is designed so that they are first-class:

* **Compile-time reflection** lets a library read a user's types and annotations and compile to direct code (`core/metaprogramming.md` §2).
* **Processors** let a library turn annotations into generated declarations — route tables, containers, builders — that are visible, cached, and bounded (`core/metaprogramming.md` §3).
* **The package manager** publishes and resolves them (`tools/package-manager.md`). The `bestie/` namespace is reserved for projects of the language maintainers, which use the same public mechanisms and have no privilege.
* **Guides** in `effective-bestie` say how to use the language well: passing and owning, functions and classes, errors and cleanup, text, concurrency, and speed.
* **Worked examples** in `effective-bestie/examples` show complete designs for a web framework, dependency injection, cross-cutting behaviour, row mapping, a job scheduler, and stream operators. They are examples, not products.

No framework may add runtime reflection or runtime scanning, because the language has neither.

Testing is not a framework: it is `bestie.lib.test` in lib, because every package — lib itself included — needs it and `bestie test` is part of the toolchain.

---

## 5. Tools (`tools`)

Official tooling shipped with Bestie.

- `bestiec` — compiler only: no fetching, no resolution (`tools/tools.md`)
- `bestie` — project and package manager: `new`, `add`, `build`, `run`, `test`, `task`, `update`, `tree`, `publish` (`tools/package-manager.md`)
- `bestie fmt` — formatter
- `bestie doc` — documentation generator
- `bestie dbg` — debugger
- `bestie heap` — memory inspector
- `bestie lsp` — language server for editors
- `bestie expand` — shows the source that processors generated
- `bestie bind` — writes `foreign` declarations from C headers

Tools evolve independently from the core language.

---

## 6. Versioning Scheme

A toolchain has **one version**, `MAJOR.MINOR.PATCH`. It covers the language, the compiler, lib, and api, which are released and tested together:

- **MAJOR** increases only when **core semantics change**
- **MINOR** adds to any layer, and may retire what lib or api announced with `removedIn`. A project that declares an older version still compiles, so a new toolchain never breaks a dependency that has not caught up. The retired code itself goes with the next MAJOR
- **PATCH** fixes mistakes and adds nothing

Each layer also has a version of its own, which changes only when that layer does. `@since` and `@deprecated` use it. `bestie --version` prints them:

```text
bestie 1.4.2 (lang 1.0, lib 1.4, api 1.3)
```

### Enforcement

Version numbers are a compiler-checked contract, not documentation. A project declares the oldest toolchain it works with, and that fixes the version of every layer (`tools/package-manager.md` §4.1):

```toml
[project]
bestie = "1.2"
```

Two annotations make that checkable (`core/annotations.md`):

* `@since(version)` — the layer version a symbol first appeared in. Using a symbol newer than the declared floor is a compile-time error.
* `@deprecated(reason, replacement, since, removedIn)` — warns at every use site, and becomes an error once the declared version reaches `removedIn`.

### What may be retired, by layer

| Layer | Deprecation policy |
| ----- | ------------------ |
| **Core** | Effectively never. Removing core syntax is a `lang` major bump and a language break |
| **Lib** | Conservative, with a stated `removedIn` — **except** symbols cited by core (§12), which cannot be deprecated at all |
| **Api** | Freely, with a stated `removedIn`, as platforms change |

This is the operational form of the cite/delegate rule in §12: citation is what moves a lib symbol from the "retirable" column to the "permanent" one, and `core/lang.md` §27 is the authoritative list of which ones have moved.

---

## 7. Binary Model

Bestie produces **fully native binaries**.

Characteristics:

- Static linking by default
- Dead code elimination
- No runtime VM
- No hidden metadata
- Symbols removed when the profile says `strip = true` (`tools/package-manager.md` §4.7)

---

## 8. Single Files and Projects

`bestie` builds one of two things:

| | A single file | A project |
| - | ------------- | --------- |
| Started with | `bestie run hello.bst` | `bestie build`, `bestie run`, in a directory with a `bestie-project.toml` |
| Layers | core, lib, api | core, lib, api |
| Other files and modules | No | Yes |
| Dependencies | No | Yes |
| Toolchain | The installed one | The one the manifest selects |
| Targets | The host, or `--triple` with an OS | Any, freestanding ones included |
| For | Scripts, experiments, small utilities | Everything else |

The layers are the same in both, because every use of lib and api is an explicit `import` anyway. A program can therefore start as one file and become a project without a change to its source.

A kernel, a driver, or a firmware image is always a project: it needs a manifest for its entry point, linker script, and machine settings (`core/freestanding.md`).

---

## 9. Project Specification

Example:

```toml
[project]
name = "acme/order-processor"
version = "1.0.0"
bestie = "1.2"                     # language, compiler, lib, api

[dependencies]
"acme/web"        = "1.5"
"acme/json"       = "3.1"
"acme/postgres"   = "0.9"

```

The full manifest format is `tools/package-manager.md` §4.

---

## 10. Dependency Resolution

All dependencies are resolved the same way, by `bestie` (`tools/package-manager.md` §5):

* Minimal version selection — the highest minimum anyone asked for, never a silent upgrade
* `[override]` in the root project corrects any part of the graph
* Locked with content checksums in `bestie.lock`
* Fetched as source, compiled by the consumer's toolchain, cached locally
* DAG validated
* Linked statically

---

## 11. Build & Linking Model

* Fully native compilation
* Deterministic linking
* Bestie code always linked statically; system libraries as the platform requires (`modules-and-packaging.md` §13.3)
* Dead code eliminated aggressively
* Artifacts: `executable`, source `library`, and C-ABI `staticlib` / `dynlib` (`modules-and-packaging.md` §13.1)

### Build Steps

1. Read the manifest, if there is one (§8)
2. Select the toolchain and check versions
3. Resolve dependencies
4. Compile & link
5. Produce native binary

---

## 12. Architectural Guarantee

Bestie layers by **change appetite**, not by dependency direction:

```
core → lib → api
```

Core is allowed to name types that live in a higher layer, the same way C's
`sizeof` yields a `size_t` that is declared in `stddef.h`. What core must never
do is hand a higher layer the **meaning of its own syntax**.

### Cite, don't delegate

* **Citing is allowed.** Core may refer to a lib or api name in a signature, an
  example, or a constraint (`array<T>.toList(): List<T>`, `range<T>` requiring
  `Comparable`). This does not make lib part of core.
* **Delegating is forbidden.** The meaning of a keyword, an operator, or a
  statement form is always defined in core. Core says what `a + b` lowers to and
  what `for (x in xs)` requires; lib supplies the protocols that satisfy it.
* **A cited name is frozen.** Once core names a lib symbol, that symbol's name
  and shape are part of the language contract and cannot be renamed or removed
  — exactly as `size_t` and `FILE` are permanently fixed by the C standard
  citing them. Everything lib does *not* export to core stays freely
  deprecatable.

This is what makes the split load-bearing: `ptr<T>` and `Iterator.next()` are
stable because core depends on them by name, while `Arena` can be dropped in a
later release because nothing in core mentions it.

### Remaining invariants

* Core remains sealed — its syntax and semantics change only under §6 versioning
* Performance guarantees originate from core
* Higher layers cannot weaken core ownership/safety semantics
* Higher layers may trade performance for ergonomics
* When a lib helper and an api type would collide on a name, **lib wins**

This separation ensures:

* Long-term stability
* Predictable performance
* Ecosystem flexibility
