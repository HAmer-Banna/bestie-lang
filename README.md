# Bestie Programming Language
**Fast as light. Native. Deterministic. No GC.**
**Control of C. Elegance of Kotlin.**
**From kernel to cloud with one language**

> Officially **`bestielang`**, **Bestie** for short — the same convention as *Golang* / *Go*.
> Use `bestielang` when searching, tagging, or naming the project; use **Bestie** when you talk about it.

---

## 🌊 Vision

Bestie is a modern compiled language designed to unify two domains that rarely meet cleanly:

- **Systems programming** — C, Zig, Rust
- **Backend & application engineering** — Java, Kotlin, Go

Bestie’s mission:

> **Bring the control and predictability of system languages to backend developers,
> and bring the clarity and expressiveness of modern OOP to systems developers.**

Bestie is built from first principles — not constrained by C/C++ legacy and not driven by academic ideology.

Where Bestie competes, how it balances speed and elegance, and its roadmap of commitments: [docs/vision.md](docs/vision.md).

---

## 💡 Why Bestie (Origin)

Bestie started from a recurring frustration: every other week there's another tutorial on *"how to do OOP in Go / Rust / Zig."*

People clearly want **clean object-oriented design *and* systems-level performance** at the same time. That combination is exactly what C++ promised — minus the elegance. So the question became simple:

> Why not a fast, native, OOP-first language that is actually pleasant to read?
> *("Have you seen lambdas in C++?")*

Bestie is that answer: the **ambition of C++** — real classes, lambdas, protocols, zero-cost abstractions, no garbage collector — rebuilt with the **discipline and ergonomics of a modern language**. Deterministic, predictable, and readable.

**The one-liner:** *Bestie is Kotlin-like syntax, designed for systems programming from day one — not bolted on afterward.*

- Kotlin developers recognize the syntax immediately.
- Systems developers get the part that matters: native code, no GC, deterministic cost, kernel-to-cloud.

Bestie chases the goals of C++ without inheriting its baggage — no undefined behavior in safe code, no hidden cost, no ceremony.

C gives control with limited safety. C++ gives power with rising complexity. Java gives safety and takes control. Rust gives safety with a high cognitive tax. Bestie exists to keep native performance, explicit memory, and a complexity budget a working engineer can hold.

OOP, FP, and procedural style are **tools**, not identities. Bestie supports all of them and enforces none of them.

---

## ⚡ Core Principles

### ✔ No Garbage Collector
Memory is explicit and deterministic.
No pauses. No hidden allocation. No unpredictable runtime behavior.

### ✔ Native performance
Bestie compiles directly to machine code with a minimal runtime.
Most decisions are resolved at **compile time** — types, memory layout, dispatch, generics, and concurrency safety.

### ✔ Deterministic by design
If a program compiles under declared ownership/safety semantics, its behavior remains predictable over time.
No hidden costs. No runtime surprises.

### ✔ Explicit control, safe by default
`own` accounting is compiler-checked. Sharing the same object at a call is `ptr<T>`, marked in source. `ptr`, FFI, and manual `free` stay visible — there is no `unsafe` block.

### ✔ Elegant and structured
A clean, Kotlin-inspired syntax with strong compile-time guarantees and a consistent mental model.

---

## 🛡️ Safety Philosophy

Bestie safety is **not about preventing malicious code**.

Bestie safety means:

> A program that stays within declared safe semantics should not silently become unstable over time.

In ownership-validated code paths, Bestie prevents:

- Forgotten frees
- Double frees
- Accidental shared mutation
- Hidden allocation
- Hidden undefined behavior

At explicit unsafe boundaries (`ptr`, FFI, manual `free`), behavior is programmer-controlled and visibly marked in source.

All without garbage collection and without runtime overhead.

---

## 🌱 Language Elements (high-level)

Bestie provides a compact but expressive core:

- `package`
- `data class` — immutable structural type
- `value class` — inline value wrapper
- `immutable class` — deeply immutable identity type
- `class` — identity type (final by default)
- `open class` / `abstract class`
- `enum` — simple tags or rich tagged variants
- `protocol` — behavior contracts (static by default)
- `fun` — compile-time resolvable functions
- `lambda` — explicit, allocation-free by default

---

## ⚙️ Performance Philosophy

Bestie guarantees **C/Zig-class performance** at the core level:

- No hidden allocation
- Static dispatch by default
- Deterministic memory layout
- Explicit concurrency
- Minimal runtime

Frameworks built on Bestie may trade performance for productivity, but never change the core cost model.

Bestie's rules also let the compiler do what a C compiler cannot: know which values a write cannot change, use a private calling convention for code no C can call, and pack tags into unused bits. How that turns into faster code and smaller data: [docs/compiler/codegen-advantages.md](docs/compiler/codegen-advantages.md).

---

## 🧱 Architecture

Bestie is structured in layers. **The language is all of them**, not core alone:

```
core → lib → api
```

- **Core** — language structure (syntax, types, ownership, `thread`)
- **Lib** — helpers (collections, `Iterable`/`Comparable`, `map`/`filter`, fibers)
- **Api** — talking to the outside (OS, files, console, HTTP, FFI)

If a helper in lib and a type in api would share a name, **lib wins**. Specs live under `docs/spec/` (`lang.md` is core syntax, not “the whole language”). The platform contract is `docs/platform.md`.

---

## 🧩 Build Your Own Frameworks

Bestie ships a language, not a framework. The ecosystem is meant to be built by its users: **we encourage you to create and publish your own libraries and frameworks** — a Ktor- or Spring-style application framework, an ORM, a DI container, serializers, validators.

You get the tools to do it: compile-time reflection and annotation processors written in plain Bestie, generating visible code with no runtime reflection ([`core/metaprogramming.md`](docs/spec/core/metaprogramming.md)), and a package manager to publish them. [Effective Bestie](docs/effective-bestie/README.md) has worked designs for a web framework, dependency injection, row mapping, and more, and guides to using the language well.

---

## 🧭 What Makes Bestie Different

- **No garbage collector.** Memory is explicit, and the compiler checks that everything owned is freed once.
- **No virtual machine.** Programs compile straight to machine code, with a runtime small enough for bare metal. A single file still runs directly, like a script.
- **Its own language, not C++ with fixes.** Bestie keeps the ambition of C++ and leaves its legacy behind. It works with C code directly, so existing libraries stay useful.
- **Frameworks are your choice.** None is built in or preferred, and yours has the full power of the language.
- **You decide what to build with it.** Browsers, engines, compilers, and backends come first in the design, but nothing stops you from writing a kernel, a numerical library, or a command-line tool. See [docs/vision.md](docs/vision.md) §1.3.

Bestie is **deterministic, native, explicit, and stable**, whatever you use it for.

---

## 🌊 Branching Model

Active development branch:

```

first-wave

```

Future architecture branches:

- `second-wave`
- `memory-core`
- `syntax-layer`
- `type-system`
- `concurrency-engine`

---

## 📘 Language Specification

- **Landing / identity** — this README
- **Platform contract** (locked pillars, layers, versioning, build) — `docs/platform.md`
- **Language spec** — `docs/spec/` (`core/lang.md` is core syntax, and `core/grammar.md` is the exact grammar; lib and api are the rest of the language)

---

## 🤝 Contributing

Contributions will open once the core language stabilizes.
Bestie evolves carefully — **core stability and predictability come first.**

Mission:

> **Unify performance, control, and clarity into one deterministic native language.**
