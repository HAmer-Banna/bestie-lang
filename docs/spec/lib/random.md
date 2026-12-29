# bestie.lib.random — Pseudo-Random Number Generation

This document defines the **Bestie Standard Random Library (`bestie.lib.random`)**.

Random belongs to **lib**, not `api`, because:

* Pseudo-randomness is a deterministic, portable algorithm — not an OS primitive
* A seeded generator produces identical sequences on every platform
* **Cryptographically secure** and **OS entropy** sources are explicitly *not* part of this module — they live in `bestie.api.os`

Bestie randomness is:

* **Explicit** — every generator is an instance; there is no hidden global RNG
* **Deterministic** — a seed fully determines the sequence
* **Reproducible** — the same seed yields the same output everywhere
* **Allocation-free in use** — making a generator allocates one small object; drawing from it allocates nothing

---

## 1. Design Principles

1. **No global RNG.** There is no implicit `random()` free function backed by hidden state. A program that wants randomness must hold a generator.
2. **Seeds are explicit.** Reproducibility is the default; entropy must be requested deliberately.
3. **Deterministic PRNG only.** This module never silently reaches for OS entropy.
4. **Separation of concerns.** Insecure-but-fast PRNG here; secure randomness in `bestie.api.os`.
5. **Distributions are functions over a generator.** The generator produces raw bits; distributions interpret them.

---

## 2. Namespacing

All random APIs live under:

```text
bestie.lib.random
```

No re-exports. No global instance.

```bestie
import bestie.lib.random
```

---

## 3. Class Kinds and Ownership Rationale

| Type | Kind | Reasoning |
| ---- | ---- | --------- |
| `Rng` | `protocol` | Behavior contract for any generator; enables swapping algorithms |
| `Pcg32` | `class` | Holds mutable internal state (advances on each draw); has identity |
| `Xoshiro256` | `class` | Same reasoning — mutable, stateful, identity-bearing |
| `Seed` | `value class` | A fixed-width integer seed; inlined; no identity |
| `UniformInt` | `value class` | Immutable bounds only; pure interpreter over an `Rng` |
| `UniformFloat` | `value class` | Same — immutable bounds, no state |

**Why generators are `class`, not `value class`:**
A PRNG *mutates* its internal state on every draw. That mutation is the whole point — two draws from the "same" generator must differ. A `value class` would be copied on assignment, silently forking the stream and breaking reproducibility guarantees. Identity and mutability are therefore required, so generators are `class`.

**Why distributions are `value class`:**
`UniformInt` and `UniformFloat` hold only their immutable bounds. They carry no draw state; all state lives in the `Rng` passed to them. They are pure, copyable, and heap-free.

**Field ownership:** No field in this module carries an `own` or `ref` qualifier. Generator state is composed of primitive integers; seeds and distribution bounds are value types. The only allocation in this library is the `.new` or `copy()` of a generator, which makes one object of a few words. A program that wants many streams creates the generators once and keeps them.

---

## 4. The `Rng` Protocol

Every generator implements a single low-level contract: produce uniformly distributed raw bits. Higher-level shaping is built on top.

```bestie
protocol Rng {
    // Next 32 uniformly distributed bits.
    fun nextBits32(): uint32

    // Next 64 uniformly distributed bits.
    fun nextBits64(): uint64
}
```

Rules:

* Implementations must be deterministic given their seed
* `nextBits32` / `nextBits64` are the only required methods
* Everything else (ranges, floats, shuffles) is derived

---

## 5. Generators

### 5.1 `Seed`

```bestie
value class Seed {
    value: uint64
}
```

* A fixed-width, reproducible seed
* Copied by value; no identity
* Two equal `Seed` values produce identical streams from the same algorithm

Construction:

```bestie
Seed.new(0xCAFEBABE)
```

> Entropy-derived seeds come from `bestie.api.os` (see §9). This module never reads entropy on its own.

---

### 5.2 `Pcg32`

A small, fast, statistically strong generator (PCG family). The recommended default.

```bestie
class Pcg32 impl Rng {
    public init(seed: Seed)
    fun nextBits32(): uint32
    fun nextBits64(): uint64
    fun copy(): own Pcg32      // explicit stream fork
}
```

Construction is a plain `.new`. The argument's type, `Seed`, already says what it is, so the constructor needs no name of its own (`core/oop.md` §11.12):

```bestie
val own rng = Pcg32.new(Seed.new(0xCAFEBABE))
```

* Deterministic: same seed → same sequence
* Mutable: each `nextBits*` call advances internal state
* `copy()` makes stream forking **explicit** — there is no accidental duplication via assignment

---

### 5.3 `Xoshiro256`

A larger-state generator for callers who want a longer period.

```bestie
class Xoshiro256 impl Rng {
    public init(seed: Seed)
    fun nextBits32(): uint32
    fun nextBits64(): uint64
    fun copy(): own Xoshiro256
}
```

```bestie
val own rng = Xoshiro256.new(Seed.new(42))
```

Same rules as `Pcg32`: deterministic, mutable, explicit forking.

---

## 6. Distributions

Distributions are **value types** that interpret an `Rng`. They hold bounds only; they never hold draw state. This keeps the stream owned by exactly one generator.

### 6.1 `UniformInt`

```bestie
value class UniformInt {
    val low: int64    // inclusive
    val high: int64   // exclusive

    public init(low: int64, high: int64)      // panics if low >= high
}

fun sample(d: UniformInt, rng: ptr<Rng>): int64
```

* Unbiased (rejection sampling internally; no modulo bias)
* `low >= high` is an invariant violation → panic

### 6.2 `UniformFloat`

```bestie
value class UniformFloat {
    val low: float64    // inclusive
    val high: float64   // exclusive

    public init(low: float64, high: float64)
}

fun sample(d: UniformFloat, rng: ptr<Rng>): float64
```

* Produces values in `[low, high)`
* `UniformFloat.new(0.0, 1.0)` is the canonical unit-interval distribution

---

## 7. Convenience Functions

Free functions operating on any `Rng`. They are thin shapers over the protocol — no hidden generator is created.

```bestie
fun nextInt(rng: ptr<Rng>, low: int64, high: int64): int64       // [low, high)
fun nextFloat(rng: ptr<Rng>): float64                            // [0.0, 1.0)
fun nextBool(rng: ptr<Rng>): bool
fun <T> shuffle(rng: ptr<Rng>, items: slice<var T>): void              // in-place Fisher–Yates
fun <T> choice(rng: ptr<Rng>, items: slice<T>): Read<T> ?              // absent if there are no items
```

Rules:

* Every function takes the generator **explicitly** as its first argument, by address: `nextInt(rng.address(), 1, 7)`. Drawing a number changes the generator, and the call shows it. A generator is a `class`, so it cannot be copied by accident, which would repeat the same numbers
* `shuffle` moves the elements within the slice, so it works for objects too, and allocates nothing
* `choice` reads one element, and copies or takes away nothing (`Read<T>`, `utils.md` §2.4). It is absent for an empty slice, and does not panic

---

## 8. Error Model

This module is almost entirely **non-fallible** by design:

* Misuse of bounds (`low >= high`) is an **invariant violation → panic**, not a recoverable error
* `choice` on an empty slice is `absent`, not an error
* There are no I/O paths, so there is nothing to fail at runtime

There is therefore no `errors` block in `bestie.lib.random`. Fallibility belongs at the entropy boundary in `bestie.api.os`.

---

## 9. Relationship to Secure Randomness

`bestie.lib.random` is **not** suitable for cryptography, tokens, passwords, or anything security-sensitive. Its generators are fast and predictable by design — an attacker who observes enough output can reconstruct the state.

Secure randomness and OS entropy live in `bestie.api.os`:

```bestie
import bestie.api.os
import bestie.lib.random

// Seed a deterministic PRNG from a one-time entropy draw.
// entropy64 is fallible -- the OS source may be unavailable.
val seed = Seed.new(try os.entropy64())
val own rng = Pcg32.new(seed)
```

The boundary is intentional:

* `bestie.lib.random` — deterministic, reproducible, fast, **insecure**
* `bestie.api.os` — entropy and cryptographically secure bytes, **fallible**, OS-backed

---

## 10. Concurrency

* Generators are **not** thread-safe. Each `nextBits*` call mutates state.
* Sharing one generator across threads without synchronization is a data race.
* The intended pattern is **one generator per thread**, each seeded explicitly (e.g. base seed + thread index) to preserve reproducibility.

```bestie
val own rng = Pcg32.new(Seed.new(baseSeed + threadIndex))
```

Distributions (`UniformInt`, `UniformFloat`) are immutable value types and are freely shareable; only the generator they are sampled against carries mutable state.

---

## 11. Intentional Non-Features

This library intentionally excludes:

* A global/default RNG instance
* An implicit `random()` free function with no generator
* Automatic entropy seeding (must be requested via `bestie.api.os`)
* Cryptographically secure generators
* Locale- or time-dependent behavior
* Implicit stream forking on copy (use `copy()` explicitly)

---

## 12. Summary

`bestie.lib.random` is:

* Explicit — generators are always passed by hand
* Deterministic — seeds fully define sequences
* Reproducible — identical output across platforms
* Frugal — a generator is one small object, and drawing, shuffling, and the distributions allocate nothing

Generators (`Pcg32`, `Xoshiro256`) are the only classes — the types that require identity and mutable state. Seeds and distributions are value types. Security lives elsewhere.

> Randomness in Bestie is **reproducible by default and secure only by explicit choice**.
