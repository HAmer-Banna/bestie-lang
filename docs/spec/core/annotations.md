# Annotations

Annotations in Bestie are **compile-time only constructs**. They exist solely to guide the compiler, tooling, and static analysis, and **introduce zero runtime cost**. No annotation metadata is retained in the generated binary.

---

## Compile-Time Semantics

* Annotations are evaluated and consumed entirely at **compile time**.
* They do **not** generate runtime reflection data.
* They do **not** incur memory overhead or execution penalties.
* They do **not** bypass ownership, visibility, or concurrency rules.
* Their primary roles include:

  * Validation
  * Static guarantees
  * Optimization hints
  * Inert metadata for external tools

This design aligns annotations with Bestie’s philosophy of *compile-time determinism*.

---

## Two Kinds of Annotation

Bestie distinguishes **annotations the compiler acts on** from **annotations that are inert data**.

* **Compiler annotations** are the closed set listed under *Predefined Annotations* below. That list is complete: an annotation the compiler acts on is defined there, or it is not one. It cannot be extended.
* **Declared annotations** may be written by any layer or by user code. On their own they are **inert data**: the compiler checks their targets and argument types, and nothing else. They gain behavior in exactly two ways, both defined in `metaprogramming.md`:
  * **Compile-time reflection** — generic code reads them as constant values (`f.annotation<Column>()`, `metaprogramming.md` §2.3).
  * **A processor** — a `processor fun` declared beside the annotation runs on each declaration that carries it and **adds** new declarations (`metaprogramming.md` §3).

```bestie
annotation ValidateRange(min: int, max: int);

@ValidateRange(min = 0, max = 100)
fun setScore(score: int): void;
```

* Annotation parameters are **named and typed**
* All arguments must be **compile-time constants**
* Applying one to a target its declaration does not permit is a compile-time error
* A declared annotation may not carry a compiler annotation — that would be a way to acquire compiler behavior indirectly

**Case says which kind it is.** Compiler annotations are `@camelCase` (`@trusted`, `@repr`, `@noInline`); declared annotations are `@PascalCase` (`@Test`, `@Transient`, `@Get`, `@ValidateRange`). A reader can tell at a glance whether the compiler acts on an annotation or a library reads it (`lang.md` §3.1.3a).

### Extension without compiler plugins

Bestie must be extensible by third parties — a Spring-style web stack, an ORM, a DI container, a driver's register map — without any of it shipping with the compiler. It is, through `metaprogramming.md`. What it does not have is **native compiler plugins**: shared libraries loaded into the compiler that can do anything.

| | Native plugin | Bestie processor |
| - | ------------- | ---------------- |
| Written in | Compiler internals, any language | Bestie |
| Can perform I/O during a build | Yes | No — pure, like `@pure` constant evaluation |
| Can change what a declaration means | Yes | No — it can only **add** declarations |
| Bounded | No | Step budget per run; one round; cached |
| Output visible | Rarely | Real source, shown by `bestie expand` |

The reasons follow from the platform pillars:

* **Compilation speed is a hard constraint** (`platform.md` §1). A processor is bounded, runs once over user source, sees only declarations, and is cached by its inputs.
* **Core defines the meaning of its own syntax** (`platform.md` §12). A processor adds declarations beside the user's; it never rewrites one.
* **Builds are reproducible and safe.** A dependency's processor cannot read your files or reach the network while you compile.

**No Lombok-style member synthesis.** A processor cannot add fields or methods *inside* a declaration, because then a class would not show what it is. It can add a separate type, extension functions, or a protocol implementation beside it — `@Builder` on `User` produces a separate class, `UserBuilder`. Most of what Lombok generates is unnecessary in Bestie anyway: fields are read directly, `val` makes them read-only, and the memberwise `init` exists already (`oop.md` §11.4). `oop.md` §11.10's rule that every field is explicitly initialized has no opt-out.

---

## Predefined Annotations

Bestie ships with a set of **built-in annotations** understood by the compiler and standard tooling. This list is complete: an annotation the compiler acts on is defined here or it is not a core annotation.

| Annotation | Targets | Effect |
| ---------- | ------- | ------ |
| `@trusted` | expression, local binding | Suppresses a compiler-inserted check the programmer undertakes to uphold: range construction (`lang.md` §6.2), checked narrowing (`types.md` §2.1), class downcasts (`oop.md` §5.2), dropping pointee `const` (`memory.md` §8.8). Searchable by design |
| `@pure` | function | Side-effect free; callable in `const` initializers (`lang.md` §4.1) |
| `@noInline` | function | Suppresses inlining for stack-trace and profiling clarity |
| `@inline` | function | Must be inlined at every call; impossible inlining is a compile-time error (`freestanding.md` §9) |
| `@cold` | function | Rarely called; optimized for size and placed away from hot code (`freestanding.md` §9) |
| `@likely` / `@unlikely` | boolean expression | Branch weight for the condition it marks (`freestanding.md` §9) |
| `@stackBound` | function | Trusted worst-case stack use for recursion or raw function-pointer calls (`freestanding.md` §8) |
| `@section` | function, module-level `val` | Emit into the named section (`freestanding.md` §6.1) |
| `@used` | function, module-level `val` | Keep even when unreferenced (`freestanding.md` §6.1) |
| `@weak` | `export` function or `val` | Weak symbol definition (`freestanding.md` §6.1) |
| `@panicHandler` | function | The function a panic calls (`freestanding.md` §3.3) |
| `@globalAllocator` | module-level `val` | The program's heap allocator (`freestanding.md` §3.4) |
| `@expose` | any declaration | Exposes the element to external tooling with a stable symbol name |
| `@since` | any declaration | Records the layer version a symbol first appeared in — below |
| `@deprecated` | any declaration | Marks a symbol for removal; warns at every use site — below |

The exact semantics of each are enforced at compile time.

**Every annotation in this table is a hint, a suppression, or metadata.** None of them changes what a declaration *is*, how it is laid out, or how a call dispatches. The linkage annotations (`@section`, `@used`, `@weak`) tell the linker where a symbol goes; the registration annotations (`@panicHandler`, `@globalAllocator`) tell the toolchain which declaration fills a role. The declarations themselves are unchanged. That is the dividing line between an annotation and a keyword in Bestie, and it is why `immutable`, `virtual`, and `override` are **keywords, not annotations**:

* `virtual` adds a type word or tag to the object and turns a direct call into an indirect one — it changes layout *and* dispatch (`oop.md` §2.3, `memory-layout.md` §7).
* `override` is a checked assertion about a hierarchy, not a hint — the compiler rejects it when it is false (`oop.md` §6).
* `immutable` changes which methods a type has (`core/immutability.md` §2.1).

All three are contextual keywords: they carry meaning in exactly one position and remain usable as identifiers elsewhere (`lang.md` §3.1.4). An annotation that changed semantics this way would make the zero-cost, no-runtime-effect promise of this document untrue.

For the same reason there are no `@noNew` / `@noInit` / `@noConstruct` annotations. Restricting construction is a **visibility** question, and visibility already answers it: an `init` declared without `public` is `internal`, so `Type.new(...)` is unavailable outside the module, and `private init` narrows it to the declaring type. Declaring any `init` at all removes the compiler-generated memberwise one (`oop.md` §11.4), so one existing rule covers what three annotations used to.

**Not core annotations.** `@repr(C)` belongs to `bestie.api.foreign` — matching a C header's declared layout is an FFI contract, not a language mode (`memory-layout.md` §13). `@layout` and `@stable` do not exist at any layer: the compiler always packs to the minimum valid representation and there is no opt-out (`lang.md` §6.3). Anything else — framework routing, test, and mapping annotations — is a declared annotation from a higher layer or a third-party package, given behavior by its processor (`metaprogramming.md`).

---

## Annotation Targets

Annotations may be applied to:

| Target | Example |
| ------ | ------- |
| Type declarations (`class`, `data class`, `value class`, `enum`, `protocol`) | `@deprecated("use Config2") class Config { ... }` |
| Functions and methods, including `init` and accessors | `@pure fun area(r: float64): float64` |
| Fields | `@expose val cache: Buffer` |
| Function parameters | `fun handle(@Named("primary") db: ptr<Database>)` |
| Local bindings and expressions | `@trusted val s = (input as Score)` |

An annotation declaration may restrict which of these it accepts; applying it elsewhere is a compile-time error:

```
error: '@pure' is not applicable to a field — valid targets: function
```

Annotations never appear on statements, blocks, or control-flow keywords. `@trusted` is the one that comes closest, and it attaches to the expression or binding whose check it suppresses — never to a block, because there is no `unsafe { }` in Bestie (`memory.md` §15).

## Evolution — `@since` and `@deprecated`

Bestie's layering is built on the premise that **lib and api may retire what did not earn its place**, while core does not (`platform.md` §12). These two annotations are how that premise is expressed in source and enforced by the compiler. Without them the layering would be a convention rather than a mechanism.

They are core annotations because the compiler acts on them and because every layer needs them — not because core expects to use them often.

### `@since`

```bestie
@since("1.4")
public fun rotateLeft(n: int): int { ... }
```

Records the version of the **declaring layer** in which the symbol first appeared. `platform.md` §6 versions each layer separately, so `@since("1.4")` on a `bestie.lib` symbol means lib 1.4.

A project declares the toolchain it targets (`modules-and-packaging.md` §3.2), which fixes the lib and api versions; a dependency declares its own version. Using a symbol newer than that floor is a compile-time error, not a link failure:

```
error: 'rotateLeft' requires lib >= 1.4, but this project declares bestie = "1.2" (lib 1.2)
```

This is what makes the version numbers in `platform.md` §6 a contract rather than a label.

### `@deprecated`

```bestie
@deprecated("use 'encodeAll' — this overload cannot report partial failures")
public fun encode(v: Value): own str { ... }

@deprecated(
    reason      = "superseded by the allocator protocol",
    replacement = "BumpAllocator",
    since       = "1.6",
    removedIn   = "2.0"
)
public class Arena { ... }
```

| Parameter | Required | Meaning |
| --------- | -------- | ------- |
| `reason` | yes | Why it is going away. May be given positionally as the first argument |
| `replacement` | no | The symbol to use instead; tooling offers it as a fix |
| `since` | no | Layer version in which deprecation began |
| `removedIn` | no | Layer version from which the symbol no longer exists, for projects that declare that version or a later one (`platform.md` §6) |

Behavior:

* Every use site produces a **warning** carrying `reason` and, when present, `replacement`.
* A use is an **error** when the project's declared version for that layer is at or past `removedIn` — deprecation windows are enforced, not merely announced.
* A deprecated declaration may use other deprecated declarations without warning, so a package can keep a retiring API working during its window.
* Deprecating a type deprecates nothing else on its own; a deprecated field or method is marked individually.
* `@deprecated` is **compile-time only**, like every annotation: nothing about it reaches the binary.

```
warning: 'Arena' is deprecated since lib 1.6 and will be removed in 2.0
         superseded by the allocator protocol
         replace with: BumpAllocator
```

### What may be deprecated

| Layer | Policy |
| ----- | ------ |
| **api** | Freely, with a stated `removedIn` |
| **lib** | Conservatively, with a stated `removedIn`, **except** cited symbols |
| **core** | Effectively never. Removing core syntax is a `lang` major version and a language break (`platform.md` §6) |

**Cited symbols cannot be deprecated.** A symbol listed in `core/lang.md` §27 is named by a core rule, so retiring it would change what a keyword or operator means. `@deprecated` on such a symbol is a compile-time error:

```
error: 'Iterator.next' is cited by core/lang.md §27 and cannot be deprecated
```

To retire one, the core citation must be removed first — which is a core change, not a library change. That asymmetry is the whole point: `Arena` is deletable precisely because no core rule mentions it, and `Iterator.next()` is permanent precisely because one does.

---

## Usage in Frameworks

Declared annotations are what frameworks are built on, for example:

* Web frameworks
* Row mapping and persistence
* Dependency injection
* Validation and schema generation

Worked examples of each of the first three are in `effective-bestie/examples`. Because annotations are compile-time only, such frameworks achieve:

* Zero reflection overhead
* Strong static guarantees
* Predictable performance characteristics

Frameworks read annotations with compile-time reflection and generate code with processors (`metaprogramming.md`). There is no runtime reflection at any layer.

---

## Design Rationale

Bestie annotations are designed to be:

* Static rather than reflective
* Explicit rather than magical
* Extensible without compiler modification — by anyone, through `metaprogramming.md`

This ensures annotations remain a **language-level tool**, not a runtime liability.
