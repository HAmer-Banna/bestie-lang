# Bestie Language — Memory Management & Ownership Model

This document defines how memory is **laid out**, **owned**, **passed**, and **freed** in Bestie.

Memory management in Bestie is:

* Manual
* Explicit
* Deterministic
* Compile-time validated
* Systems-grade

Bestie does **not** hide memory.
It makes memory **predictable, inspectable, and intentional**.

There is **one memory model**, unified across system and backend domains.

---

## 1. Design Goals

The memory model exists to satisfy the following constraints:

1. **Native performance**
2. **Deterministic layout and lifetime**
3. **No garbage collection**
4. **No hidden or implicit memory behavior**
5. **Minimal cognitive overhead**
6. **Uniform rules for all domains**

Bestie rejects designs where:

* Safety is optional
* Allocation is implicit
* Different subsystems use different memory rules

Low-level operations — raw pointers, FFI, manual `free` — are **first-class** and always explicit at the call site. They are a normal, expected part of writing Bestie, not a quarantined mode you step into. The compiler verifies everything it can prove and steps back precisely where you tell it to; what it can't prove, you uphold yourself. This is the same deal a systems engineer already lives by, made visible and searchable.

---

## 2. Why Bestie Has an Ownership System

Bestie was designed for **systems programmers and backend engineers**.

One of the earliest design questions was deceptively simple:

```bestie
class Student {
    val address: Address
    val course: Course
}
```

What should happen when we call:

```bestie
student.free()
```

Should it:

* Free `Student` only?
* Free `address`?
* Free `course`?
* Free everything transitively?

Different languages answer this implicitly.
Bestie refuses to.

### 2.1 The Core Problem

In real systems:

* Some fields are **owned**
* Some fields are **shared**
* Some fields are **borrowed**
* Some fields outlive the object
* Some must not be freed

Making this implicit leads to:

* Double frees
* Leaks
* Hidden sharing
* Runtime ownership bugs

### 2.2 The Explicit Answer

Bestie introduces **ownership qualifiers** to make intent unambiguous:

```bestie
class Student {
    val own address: Address
    val ref course: Course
}
```

This expresses **lifetime responsibility** directly in the type system.

* `Student` **owns** `address`
* `Student` merely **refers to** `course`

Now the behavior of `student.free()` is obvious.

---

## 3. Memory Regions

Bestie recognizes three conceptual memory regions.
These are **semantic**, not exposed as language modes.

### 3.1 Stack

Used for:

* Value types
* Objects that live in one function (§12.1)
* Function-local variables
* Temporaries

Properties:

* Deterministic lifetime
* Compile-time known layout
* Zero allocation cost

All values are stack-allocated unless they are part of something that lives elsewhere.

---

### 3.2 Heap

Used only when:

* `new()` is explicitly invoked
* Ownership must outlive the current scope
* Dynamic size requires it

Heap allocation is **never implicit**. `new()` is where it may happen, and at most once: the compiler leaves it out when the object can live in its owner or on the stack (§12).

Example:

```bestie
val own user = User.new()
```

---

### 3.3 Static / Read-only Memory

Used for:

* Constants
* Immutable literals
* Compile-time known values

Example:

```bestie
math.PI
```

---

## 4. Value Semantics vs Reference Semantics

### 4.1 Value Types

Value types are **copied on assignment**. Every binding holds its own independent copy. No heap allocation is required simply to hold the value.

| Kind | Value type? | Notes |
| ---- | ----------- | ----- |
| Primitives (`int`, `float64`, `bool`, `byte`, …) | ✅ | Stack-allocated, zero overhead |
| `str` | ✅ | A view: copying it copies two words, never the text. `own str` is the owner of text, and is moved (`types.md` §3) |
| `tuple` | ✅ | Laid out inline, copied structurally |
| `array<T>[N]`, `simd<T>[N]` | ✅ | All elements, inline (`types.md` §5, §5a) |
| `value class` | ✅ | Copy-by-value, inlined at point of use |
| `data class` | ✅ unless it has `own` fields — see §4.4 | Copy-by-value, deeply immutable |
| `enum` (tag-only) | ✅ | Integer tag, no heap |
| `enum` (with payload) | ✅ unless contains `own` fields — see §4.3 | Discriminated union, stack-allocated |

Properties:

* Copied on assignment — each binding is independent
* Thread-safe by default — no shared mutable state possible through value semantics
* No ownership tracking required for the value itself

---

### 4.2 Reference Types

The following class kinds are **reference types**. A value of these kinds is a reference to an object, not the object itself. The object is on the heap, unless the compiler finds a cheaper place that makes no difference to the program (§12).

| Kind | Reference type? | Notes |
| ---- | --------------- | ----- |
| `class` | ✅ | The default, with identity semantics |
| `open class` | ✅ | Same, plus a type word of 4 bytes, or a shorter tag, when the hierarchy has `virtual` methods (`memory-layout.md` §7, §8) |
| `abstract class` | ✅ | Cannot be instantiated directly |

A `class` is an identity. It is **not copyable**. To hold one you either **own** it or **point** at it. §6 gives the rules for passing one to a function. To store one on another object without owning it, the field is `ref` (see §5).

Indirection and ownership exist **only** via explicit constructs:

* `own` — this slot or parameter is responsible for freeing (fields, collection elements, move parameters)
* `ref` — this **stored slot** is not responsible for freeing (fields and collection elements only — never function parameters)
* `ptr<T>` — a raw address: no lifetime or ownership guarantees; used to share or mutate the same object at a call boundary (C/Go style)

There is no implicit reference behavior. No class kind is automatically reference-counted or garbage-collected.

**`ptr<T>` is itself a value type** — a single machine word holding an address. It is copied by assignment, carries no ownership obligation, and is therefore a valid pointee and a valid element anywhere a value is allowed: as a field, as a collection element (`array<ptr<T>>` — see §11.4), or as the target of another pointer (`ptr<ptr<T>>` — see §8.6). Copying a `ptr<T>` duplicates the address, not the pointee; this aliasing is allowed precisely because raw pointers are explicit, unowned, low-level indirection.

---

### 4.3 `enum` with `own` Payload — Move-Only Semantics

An `enum` variant that holds an `own` field becomes **non-copyable** — copying the enum would duplicate an ownership obligation, which is forbidden.

```bestie
enum Result {
    Ok(own Response)    // owns a heap-allocated Response
    Err(int)
}
```

Rules:

* An `enum` value containing an `own` field must be **moved**, not copied
* The ownership obligation follows the move — the source binding becomes invalid
* An `enum` where no variant carries an `own` field retains normal value (copy) semantics
* The compiler infers move-only status from the presence of `own` in any variant's payload
* The status belongs to the **type**, not to the variant a value holds at the moment: a `Result.Err(5)` is moved too
* A local or a field of such a type needs no `own`, because the type already says it: `freeDeep()` on the object frees what the field holds, and `free()` is an error while it holds something (§7). A parameter that takes the value and a collection element do say it, `own r: Result` and `List<own Result>`, as for any owned value

**Discharging one.** The obligation ends in one of the usual ways (§5.1):

| To | Write |
| -- | ----- |
| Look at the payload | `switch (r)` or `if (r is Result.Ok(val resp))` — a borrow; `r` still owns it |
| Take the payload out | `switch (move r) { case Result.Ok(val own resp) => … }` — `resp` is now the owner (`lang.md` §24.7) |
| Free whatever it holds | `r.freeDeep()` — frees the payload of the current variant, and does nothing if that variant owns nothing |
| Hand the whole value on | `move r` |

---

### 4.4 `data class` with `own` Fields — Move-Only Semantics

A `data class` may own data, and most real ones do, because they hold text:

```bestie
data class User {
    id: int64
    own email: str
}

val ann = User.new(id: 1, email: "ann@example.com")
defer ann.freeDeep()

fun show(u: ptr<const User>) { println(u.val.email) }      // look at it
fun store(own u: User) { … }                               // keep it
```

Rules:

* The type is then **move-only**, by the rules of §4.3: copying it would give one text two owners. `val b = ann` is a compile-time error. Write `move ann`, or `ann.deepCopy()` for a second, independent value (`lib/utils.md` §7).
* **A generic function that returns a `T` hands the value over.** When `T` is move-only, the caller owns the result and must discharge it, as with `json.parse<User>(input)`. A generic function that only reads takes a `ptr<const T>`.
* A `data class` whose fields are all copyable is copied as before. A field of a move-only type makes the outer type move-only too.
* An `own` field must be deeply immutable, like everything in a `data class`: an `own str`, an `immutable class`, or a collection with the `immutable` variation. An `own List<int>` is a compile-time error.
* Everything else about a `data class` stays: structural equality compares the text and not its address, no field can be written, and it has no identity.
* `freeDeep()` frees the owned fields. A value whose text is all constant has nothing to free, and `freeDeep()` costs one check for each text (`types.md` §3).

A `value class` cannot own anything. It is for small values that are copied freely, and it may hold a view instead (`types.md` §6).

---

## 5. Ownership Qualifiers — `own` and `ref`

`own` and `ref` are **ownership qualifiers**, not containers and not types.

They answer **who frees this stored slot**. They appear on **fields and collection elements**. `own` also appears on parameters and returns to **move**. `ref` never appears on a function parameter, local borrow, or return type.

Two questions, two places:

1. On a field (or collection element): **do I free this?** → `own` or `ref`
2. On a call: **copy, move, or point?** → `T`, `own T`, or `ptr<T>` (see §6)

They may appear before or after `val` / `var` on fields:

```bestie
val own address: Address
own val address: Address

var ref course: Course
ref var course: Course
```

All forms are equivalent.

---

### 5.1 `own` — Ownership

`own` means:

* This value has **exactly one owner**
* That owner is responsible for freeing it
* Ownership transfer is explicit
* Aliasing is forbidden

Example:

```bestie
val own user = User.new()
```

Rules:

* `own` values cannot be copied
* `own` values cannot be implicitly shared
* `own` values enter a lambda only by an explicit `[move x]` capture, which makes the lambda an owner (`fp.md` §7.7)
* Ownership transfer must be explicit
* Moved-from bindings are invalid and cannot be used
* Ownership back-links must use a `ref` field or `ptr`, not `own`

**A binding that receives an object says `own`.** `val own u = User.new()` shows at a glance that this name must be freed, moved, or returned, and leaving `own` out is a compile-time error that offers it:

| The value is | Write |
| ------------ | ----- |
| A `class` object: from `.new`, a named constructor, a collection literal, or a function returning `own T` | `val own u = …` |
| New text | `val own s = …` (`types.md` §3) |
| A type that is move-only by its declaration: an `enum` or a `data class` that owns something (§4.3, §4.4) | `val r = …` — the type already says it |
| Anything copyable | `val n = …` |
| A `const`, or a module-level `val` | No `own`: static data has no owner (`lang.md` §4.1, §4.2) |

In ownership-validated code, every successful `new()` creates exactly one **ownership obligation**.
The compiler tracks that obligation flow-sensitively until it is discharged exactly once by one of these actions:

* `free()`
* `freeDeep()`
* transfer to another owner via `move`
* return to the caller as an owned result

If an ownership obligation reaches the end of its valid lifetime without being discharged, the compiler reports a **leak error**.
If the same obligation is discharged more than once, the compiler reports a **double-free error**.

This guarantee applies to code that stays within `own` accounting. Explicit low-level paths through `ptr`, FFI, or `@trusted` constructs are the programmer's responsibility — the compiler steps back exactly where you ask it to, and nowhere else.

---

### 5.2 Ownership Transfer

Ownership may be transferred via `move`:

```bestie
val own a = User.new()
val own b = move a
```

After move:

* `a` becomes invalid
* Any use is a compile-time error

#### 5.2.1 Moving Out of a Field or Element — the Place Becomes `absent`

A local can be left invalid after a move, because nothing reads it again. A **field** or **collection element** cannot: it lives inside an object that is still in use, and a half-moved object has no meaning. So `move` on a place depends on whether the place can be empty:

| Place | `move place` |
| ----- | ------------ |
| Local binding | Yields the value; the binding is invalid afterwards (§5.2) |
| `own T ?` field, element, or binding | Yields `own T ?`; the place is left **`absent`** and stays valid |
| `own T` field or element (not optional) | ❌ compile-time error — the object would hold a field with no value. Declare the field `T ?`, or use `swap` |

```bestie
class Stack {
    var own top: Node ?          // absent = empty stack

    fun pop(): int ? {
        val own first = move this.top ?: return   // top is now absent
        this.top = move first.next                     // first.next is now absent
        val v = first.value
        first.free()
        return v
    }
}
```

This is Bestie's answer to Java's `x.next = null`. In Java, nulling a field does two things: it marks the slot empty, and it lets the garbage collector reclaim the object. Bestie has no garbage collector, so it separates them. `move` empties the slot and hands you the object; you then `free()` it, store it, or return it, and the leak check of §5.1 makes sure you do one of the three.

**Assigning over an occupied `own` place is a leak.** `this.top = x` would lose the object `top` held. Assignment to an `own` field or element is allowed only where the compiler can see that the place is empty on every path: inside `init` before the first assignment, or after a `move` out of it in the same function. Anywhere else it is a leak error. To put a new value in and get the old one back in one step, use `swap`.

**`swap(a, b)`** exchanges the contents of two writable places of the same type. It is a core built-in, like `sizeOf`. No ownership obligation is created or discharged: each object still has exactly one owner, just a different one. It lowers to three register-sized moves.

```bestie
var own spare: Node ? = Node.new(value: 0)
swap(this.top, spare)            // spare now holds the old top, which must still be discharged
```

---

### 5.3 `ref` — Stored Non-Owning Slot

`ref` means: **this stored slot does not free the object**. Someone else owns it. The compiler does not track that owner's lifetime — that is the programmer's responsibility (the target must outlive the slot). `free()` / `freeDeep()` skip `ref` fields.

`ref` is allowed **only** on:

* Class fields (`class` / `open class` / `abstract class`)
* Collection element types (`List<ref User>`, `Set<ref User>`, …)

It is **not** a function-parameter mode, not a local loan, and not a return type. To share or mutate the same object in a function, use `ptr<T>` / `ptr<const T>` (§6).

```bestie
class Student {
    val own address: Address    // Student frees address
    val ref course: Course      // Student does not free course
}

fun printUser(user: ptr<const User>) {
    print(user.val.name)
}
```

Rules:

* `ref` never implies ownership
* `ref` is a qualifier, not a type constructor — the field's type is still `Course`, not `ref Course`
* A `ref` field does not create a compile-time-tracked borrow
* **A `ref` slot is filled from a pointer.** `this.course = c`, where `c` is a `ptr<Course>`, stores the address; reading `this.course` gives the object. The generated `init` therefore takes a `ptr<Course>` for a `ref` field, and the caller writes `Student.new(address: move home, course: math.address())`. A `ptr<const Course>` is refused, because the object can be changed through the field
* You cannot stack qualifiers (`ref own`, `own ref` are meaningless and rejected)

---

## 6. Function Calls — Copy, Move, or Point

A value is copied, moved, or pointed at when it is passed, and the signature says which. There is no fourth way, and there is no function-level `ref`.

| The function wants to | Parameter | Call | Afterwards, the caller |
| --------------------- | --------- | ---- | ---------------------- |
| Use a small value | `p: Point` | `f(p)` | still has its own |
| Read an object | `s: ptr<const Shape>` | `f(s.address())` | still owns it, unchanged |
| Change an object | `s: ptr<Shape>` | `f(s.address())` | still owns it, perhaps changed |
| Keep or free an object | `own s: Shape` | `f(move s)` | no longer has it |

The last three rows are for a `class`, and for any other type that owns something. The same three forms serve a device driver and a web handler. A system programmer reads them as `const T*`, `T*`, and a documented transfer of ownership. A backend programmer reads them as "look", "change", and "take".

### 6.1 Copy — `fun f(u: T)`

Default. The callee receives an independent copy. Mutating the parameter does not affect the caller.

A parameter is a `val` binding unless declared `var` — the same rule as variadic parameters (`fp.md` §9):

```bestie
fun length(v: Vec3): float32 { ... }           // val: read-only in the body
fun normalized(var v: Vec3): Vec3 { ... }      // var: a private, modifiable copy
```

**A `val` parameter is a copy in meaning, not necessarily in machine code.** A value type of up to four machine words, or up to four floats, travels in registers. So does a `simd` value of up to four vector registers. For a larger one — a big `value class`, an `array<T>[N]` — the compiler passes a pointer to the caller's storage instead of copying it. Nothing can observe the difference: the callee cannot write a `val` parameter, and the caller is suspended for the duration of the call. The one exception is raw-pointer aliasing — writing, through a `ptr<T>`, to storage that was passed as a `val` parameter of the same call is the programmer's responsibility, like every other `ptr<T>` write. A `var` parameter is always a real copy, because the callee may modify it.

Copy is allowed only when `T` is copyable: primitives, `value class`, `data class` without `own` fields, `enum` without `own` payloads, `array` of copyable elements, `ptr<T>` (copies the address), `slice<T>` and `str` (copy the view words — the source must still outlive the view). An `own str` that is passed to a `str` parameter is viewed, not copied or moved.

```bestie
fun translate(p: Point): Point {          // Point is a value class — copied
    return Point.new(p.x + 1, p.y)
}
```

**A `class` has no copy, so it has no plain parameter.** `fun f(u: User)` is a compile-time error when `User` is a `class`, an `open class`, or an `abstract class`:

```
error: 'User' is a class and cannot be passed by copy
  write 'u: ptr<const User>' to read it
        'u: ptr<User>'       to change it
        'own u: User'        to take it over
```

Passing the reference silently would be Java's aliasing, where nobody can tell from the call whether the object is changed or kept. Copying it silently would allocate.

**Generic parameters follow the same rule.** A plain `x: T` needs a copyable `T`, so calling the function with a `class` is a compile-time error at the call, which names the parameter. Generic code that only reads takes `x: ptr<const T>`, which works for every type. A parameter whose type is a protocol is generic in the same sense (§10.1.4): `out: ptr<Writer>`, not `out: Writer`.

### 6.2 Move — `fun f(own u: T)`

Ownership enters the function. The caller’s binding is invalid after the call (same as `move`).

```bestie
fun process(own data: Data) { ... }

val own d = Data.new()
process(move d)
process(Data.new())          // a new object has no other owner, so there is nothing to move
```

Use this when the callee must free the object or store it in an `own` field. The callee then owes the discharge: a path that neither frees, stores, returns, nor passes on `data` is a leak error in the callee (§5.1).

### 6.3 Point — `fun f(u: ptr<T>)` / `ptr<const T>`

Same object, C/Go style. No copy of `T`, no ownership transfer. Mutation through `ptr<T>` is visible to the caller. `ptr<const T>` is read-only.

```bestie
fun bump(p: ptr<Counter>) {
    p.val.n += 1
}

fun nameOf(u: ptr<const User>): str {
    return u.val.name
}

val own c = Counter.new(n: 0)
bump(c.address())
```

* **`.address()` is explicit**, so a call that may change an object looks different from one that copies a value. `ptr<T>` converts to `ptr<const T>` by itself.
* **A pointer parameter never owns.** The callee cannot give away or free what it only points at. `move u.val`, `u.val.free()`, `u.val.freeDeep()`, and a call to a consuming method (`oop.md` §9.1.1) through a pointer are compile-time errors. An `own T ?` **field** of the object may still be moved out through a `ptr<T>`, because the object stays whole (§5.2.1).
* **The object is alive for the whole call.** The caller waits, and still owns it. A callee that uses the pointer only until it returns is therefore correct without any further check, and this is what almost every function does.
* **A callee that keeps the pointer** — in a field, a collection, or another thread — takes on the C rule: the object must live longer than the place that keeps it, and the compiler does not check that. If the callee should be responsible for the object, take `own` instead.
* **An object that may be missing** is `ptr<const User> ?`. Taking the address of a `User ?` place gives exactly that type (§8.3).
* A new object cannot be pointed at before it has an owner: `f(User.new().address())` is a compile-time error, because nobody could free it. Give it a name first.

### 6.4 Return Values

Default return is by value (copy of a copyable `T`).

```bestie
fun makeId(): int {
    return 42
}
```

When the function produces a heap `class`, ownership is transferred to the caller:

```bestie
fun createUser(): own User {
    return User.new()
}
```

`fun createUser(): User` is accepted as the same transfer for a newly created `class` — the caller owns the result. The explicit `own` form is allowed for readability.

Rules:

* Copyable returns copy
* Returned `class` / `own` values transfer the ownership obligation to the caller
* There is no `ref` return type — return a copy, return `own`, or return `ptr<T>` (programmer-upheld lifetime)
* Returned `own` values cannot be duplicated by assignment
* An object that is only pointed at cannot be returned as an object: `return u.val` is a compile-time error for a `class`. Return the pointer, or `u.val.deepCopy()`

### 6.5 The Receiver — `x.f()`

A method works on the object itself. `x.f()` passes the address of `x`, for a `class` and for a value type alike. Nothing is copied or moved, and no `.address()` is written, because the object is already named in front of the dot.

* Whether a method may change `x` depends on what `x` allows, and the compiler checks it from the method's body (§10.1.3).
* Inside the method, `this` is the object. To hand it to a function, write `this.address()`.
* A method declared with `own this` takes the object over, as an `own` parameter does (`oop.md` §9.1.1).

### 6.6 A Second Name for the Same Object

Some constructs give an object that already has an owner a second name for a short time:

| Construct | Example |
| --------- | ------- |
| `if`-let, `while`-let (`absence.md` §5) | `if (val n = this.top) { … }` |
| A type test (`oop.md` §5.5) | `if (s is Circle as c) { … }` |
| A `case` that names a type or an owned payload (`lang.md` §24) | `case Circle as c => …` |
| A loop over elements that are objects | `for (u in users) { … }` |

They all follow one set of rules:

* The name is **the same object**. Nothing is copied.
* It allows what the original allows. When the original is reached through a `ptr<const T>`, the name is read-only too.
* It cannot be moved, freed, stored, or returned. While it exists, the original cannot be moved, freed, or assigned. The compiler checks this inside the block, which needs no lifetime analysis.
* To pass the object on, point at it: `highlight(c.address())`.

Outside these constructs there is no second name. For a `class`, `val b = a` is a compile-time error, and so is `val b = p.val`. Write `move a` to take the object, `a.address()` to point at it, or `a.deepCopy()` for another one.

### 6.7 Base Classes — the Object Keeps Its Own Type

A function that takes a base class works for every subclass:

```bestie
fun describe(s: ptr<const Shape>): own str = switch (s.val) {
    case Circle as c    => "circle r=${c.radius}"
    case Rectangle as r => "rect ${r.width}x${r.height}"
}

val own c = Circle.new(radius: 2.0)
println(describe(c.address()))            // ptr<Circle> becomes ptr<const Shape>
```

**Pointing.** `ptr<Circle>` converts to `ptr<Shape>` by itself, and `ptr<const Circle>` to `ptr<const Shape>`. It is the same address, because a base's fields have the same offsets in every subclass (`memory-layout.md` §6). The object is not copied, so no part of it is cut off, as C++ cuts a `Circle` that is passed as a plain `Shape`.

* The conversion applies to one level only. A `ptr<ptr<Circle>>` is not a `ptr<ptr<Shape>>`, and a `List<own Circle>` is not a `List<own Shape>`: through the second type, a `Rectangle` could be stored where a `Circle` is expected.
* A whole object is never written through a pointer. `s.val = other` and `swap(a.val, b.val)` are compile-time errors for a `class`, because the two objects may have different types and sizes.

**Testing and casting** look at the object, so they are written on `s.val`: `s.val is Circle as c`, `switch (s.val)`, `(s.val as Circle).address()`. On the pointer itself, `s is Circle` is a compile-time error.

**Owning.** `own Circle` converts to `own Shape` only when `Shape` has a **run-time type**: it or a base of it has a `virtual` or `abstract` method, or its hierarchy is `sealed`. The object then carries its type (`memory-layout.md` §7, §8), so freeing it as a `Shape` runs the `deinit` of `Circle` and releases the size of a `Circle`. Without a run-time type, nothing at run time could tell what to free:

```
error: 'Circle' cannot be owned as 'Shape': Shape has no run-time type, so freeing it could not find Circle's deinit and size
  give Shape a 'virtual' method, or declare it 'sealed'
```

C++ compiles the same code, and the result is undefined behavior unless someone remembered a virtual destructor. Pointing at such an object as a `Shape` stays allowed, since a pointer never frees. A test or a downcast on it is a compile-time error, because there is nothing to read the answer from.

### 6.8 What the Compiler Guarantees at a Call

| Mistake | Result |
| ------- | ------ |
| Passing a `class` by copy | Compile-time error (§6.1) |
| Using an object after `move` | Compile-time error (§5.2) |
| Pointing at and moving one object in the same call: `f(a.address(), move a)` | Compile-time error |
| Freeing or moving an object through a pointer to it | Compile-time error (§6.3) |
| Writing through a `ptr<const T>`, directly or in a method | Compile-time error (§10.1.3) |
| Losing `const` on the way, without `@trusted` | Compile-time error (§8.8) |
| `val p = x.address()`, then using `p` after `x.free()` or `x.freeDeep()` in the same function | Compile-time error |
| Freeing an object as a base without a run-time type | Compile-time error (§6.7) |
| Forgetting to free an `own` parameter | Leak error in the callee (§6.2) |
| Keeping a pointer longer than the object lives | **Not checked.** The programmer's responsibility |
| Writing one object through two pointers, or from two threads | **Not checked.** The programmer's responsibility (`concurrency.md`) |

The last two rows are the whole price of having no lifetime solver. Both need a pointer that is stored or shared, so code that only passes pointers down through calls never meets them.

---

## 7. Deallocation and Ownership Discharge

### 7.1 `free()`

```bestie
student.free()
```

`free()`:

* If the object's class declares a `deinit()` (see oop.md §11.11), runs `deinit()` **first**, before releasing any storage
* Frees **only the object itself**
* Does **not** recurse into owned fields
* Is valid only when all direct `own` fields have already had their ownership obligations discharged
* Is a compile-time error if live direct `own` fields would be leaked

---

### 7.2 `freeDeep()`

```bestie
student.freeDeep()
```

`freeDeep()`, in order:

* Runs the object's `deinit()` first, if one is declared (see oop.md §11.11)
* Recursively frees all `own` fields, in **reverse** declaration order
* Skips all `ref` fields
* Releases the object's own storage last
* On a value whose type is a base class, does all of this for the object's real type (§6.7)
* Is a compile-time error when the object, or anything it owns, has a `private deinit()` (`oop.md` §9.1.1): such an object is ended by its own methods

The behavior of `freeDeep()` is **entirely determined at compile time**.

For deterministic ownership cleanup:

* Use `freeDeep()` for ownership trees
* Or free owned fields manually before `free()`

### 7.3 Ownership Accounting Rule

For ownership-validated code, Bestie enforces a simple invariant:

> every `new()` must be matched by exactly one ownership discharge.

The compiler maintains this accounting through moves, returns, container ownership, and explicit frees.
This is how Bestie avoids C-style leaks while staying simpler than Rust's full lifetime system.

---

### 7.4 Compiler Role — Report Only, No Implicit Cleanup

The compiler **does not silently insert `free()` or `freeDeep()` calls**. It is a static analysis and error reporting engine, not an implicit memory manager.

| Compiler behavior | When triggered |
| ----------------- | -------------- |
| **Leak error** | An `own` value's obligation is not discharged before it goes out of scope |
| **Double-free error** | An ownership obligation is discharged more than once |
| **Use-after-move error** | A moved-from binding is accessed |

These are compile-time errors. The program does not compile.

There is no RAII-style auto-drop at scope exit. The programmer must explicitly call `free()`, `freeDeep()`, or `move`. This is a deliberate design choice: implicit cleanup is hidden behavior, and Bestie refuses to hide memory.

```bestie
fun bad() {
    val own u = User.new()
    // ❌ compile error: ownership of 'u' is not discharged before scope exits
}

fun good() {
    val own u = User.new()
    u.freeDeep()    // ✅ explicit discharge
}
```

**When a later step fails.** The obligation holds on every path, and a `try` is a path out of the function. An object that is built and then returned must therefore be freed when a step in between fails. `errdefer` says that in one line (`lang.md` §23.5):

```bestie
fun open(cfg: ptr<const Config>): own Session ! NetError {
    val own s = Session.new(cfg)
    errdefer s.freeDeep()     // without this line: leak error at the 'try' below
    try s.handshake()
    return s
}
```

This is still the programmer's own `freeDeep()`, written where it can be read. The compiler adds nothing; it only checks that no path is missing.

**Exception — construction failure cleanup:**

The compiler inserts cleanup in three cases only. The first is fallible `init()` failure (see oop.md section 11.6). When a fallible `init()` returns an error, the compiler emits field-drop logic in reverse initialization order before returning the error to the caller. This is not silent: it is a specified protocol that is deterministic and part of the construction contract. The programmer declares the failure path with `! ErrorSet`; the compiler handles the cleanup mechanics for the already-initialized fields. This is not RAII — it is a well-defined, bounded exception to the no-implicit-cleanup rule, scoped entirely to the construction failure path.

**Exception — text built inside a call:**

An `own str` that is produced in the middle of an expression and only viewed there, as in `println("Hello ${name}")`, has no name that could be used to free it. The compiler frees it when the statement ends (`types.md` §3). This covers text only. The value is never bound, so no obligation that the programmer can see is discharged in secret, and the allocation is written at the place where it happens. Any other owned value that is produced and not bound is a leak error.

**Exception — a call that is never made:**

Arguments are evaluated from left to right (`lang.md` §15.6). When one of them leaves the function, because a `try` fails or a `?: return` is taken, the arguments before it may already have produced owned values. The call that would have taken them never happens, and they have no names:

```bestie
return User.new(
    email: try textColumn(row, "email"),      // new text
    name:  try textColumn(row, "name")        // if this fails, the email is freed
)
```

The compiler frees these values, in reverse order, as `freeDeep()` does. It is the same case as a failed `init()`: an object that was begun and never completed.

* It covers values that were **produced in the expression and would have been moved into it**: `own` arguments, and the elements of a collection literal or a tuple.
* **A value with a name is not affected.** In `f(move a, try g())`, `a` is moved only when `f` is called. If `g` fails, `a` is still ours, and an `errdefer` must free it.
* A value that cannot be freed this way, because its type has a `private deinit()` (`oop.md` §9.1.1), needs a name first. Producing it before an argument that may leave is a compile-time error.

---

### 7.5 Destruction Hook (`deinit`) — Explicit, Not RAII

A class may declare a `deinit()` cleanup hook (see oop.md §11.11) for teardown that field drops alone cannot express — closing a socket, releasing an FFI handle, or `c.free()`-ing a `ptr<T>` field (§10.1.1).

`deinit()` does **not** reintroduce RAII:

* It is invoked **only** because the programmer explicitly calls `free()` or `freeDeep()`. It never runs at scope exit, and the compiler never inserts the call.
* The ownership accounting of §7.3 and the leak / double-free errors of §7.4 are unchanged — `deinit()` is the *body* of an explicit discharge, not a new implicit one.
* It runs **before** the object's storage is released, and for an ownership tree (`freeDeep()`) **before** the `own` fields are dropped. For an `open`/`abstract class` hierarchy it chains most-derived-first, reversing the `super.init(...)` order.
* It is **not** run on construction failure — the partial-init drop path (§11.6 in oop.md, and the exception in §7.4) frees already-initialized fields only; a never-completed object has no `deinit()`.

This keeps the model's rule intact: cleanup happens **with** the developer's explicit `free()`, never behind their back.

---

## 8. Raw Pointers (`ptr<T>`)

### 8.1 Definition

`ptr<T>` represents a **raw memory address**, not ownership.

Rules:

* No ownership semantics
* No lifetime guarantees
* No implicit dereferencing
* Never the zero address — a pointer that may be missing is `ptr<T> ?` (§8.7)
* A pointer is an address and nothing more — no hidden provenance (§8.7)
* Explicitly raw and low-level by design — guarantees are the programmer's to uphold
* First-class: no pointer operation requires `@trusted`; removing pointee `const` is the one marked exception (§8.8)
* Truthful about writing: a `ptr<T>` can write, a `ptr<const T>` cannot, and no operation loses a `const` silently (§8.3, §8.8)

---

### 8.2 Addressability Model

Ownership and addressability are **orthogonal**.

Having an address does **not** imply ownership.
Having ownership does **not** require exposing an address.

---

### 8.3 `.address()` — A Pointer to a Value

`.address()` is how a pointer to something the program already has is made. There are two other sources, both for addresses that do not come from a Bestie value: `ptr<T>.fromAddr(u)` turns an integer address into a pointer (§8.7), and `s.base()` gives the first element of a slice (§8.5.2).

```bestie
value.address()
```

`.address()` returns a pointer to the **language-level memory representation**.

> `.address()` never lies about what it points to.

**One rule decides the result.** If the program may assign to the place directly, `.address()` gives `ptr<T>`. If it may not, `.address()` gives `ptr<const T>`. Taking an address never adds a permission and never loses one.

| Place | `.address()` |
| ----- | ------------ |
| `var` holding a value type — a primitive, `tuple`, `array`, `enum`, `value class`, `data class`, or another pointer | `ptr<T>` |
| `val` holding a value type, including a parameter not declared `var` | `ptr<const T>` — the binding freezes the value (`immutability.md` §4) |
| `const` | `ptr<const T>`, pointing into `.rodata` |
| An object of a `class`, `open class`, or `abstract class`, whether its name is `val` or `var` | `ptr<T>` — a `val` freezes the name, not the object |
| The same object reached as `p.val` through a `ptr<const T>`, or by a second name for it (§6.6) | `ptr<const T>` |
| An object of an `immutable class`, or an `.immutable` collection | `ptr<const T>` |
| A field `x.f` of a value type | `ptr<F>` if `f` is `var` and `x` may be written; otherwise `ptr<const F>` |
| An element `a[i]` of a value type | `ptr<T>` if `a[i] = v` is allowed; otherwise `ptr<const T>` |
| An element `a[i]` of a collection, whatever `T` is | `ptr<T>` if the collection may be changed; otherwise `ptr<const T>`. The type must have places (`lang.md` §15.3), so a `Map` value has no address this way |
| `this` | `ptr<T>` in a class; `ptr<const T>` in a value kind or an `immutable class`. Using it as a `ptr<T>` makes the method one that writes (§10.1.3) |
| `Atomic<T>`, alone or inside `Isolated<…>` | `ptr<Atomic<T>>`, even for a `val` — being changed is its purpose, and its operations are its only writes |
| `foreign var` / `foreign val` | `ptr<T>` / `ptr<const T>` |
| Runtime resource | `ptr<const T>` |

```bestie
var hits: int = 0
val limit: int = 100
const MAX: int = 4096
val own user = User.new(name: "Ada")      // User is a class

hits.address()         // ptr<int>
limit.address()        // ptr<const int>
MAX.address()          // ptr<const int> — no copy into a variable first
user.address()         // ptr<User>
```

`.address()` needs a **place**. A literal or the result of a call has none, so `5.address()` and `f().address()` are compile-time errors: bind the value to a name first. A `const` always has one, because taking its address is what puts it in `.rodata` (`lang.md` §4.1).

**`.address()` on a `T ?` place returns `ptr<T> ?`.** An absent place yields absent; a present place yields a pointer to the inner value. Absence stays absence — there is no zero address to test by hand. This is how a loop walks a chain of `own T ?` links without taking ownership of them (`fp.md` §3.5):

```bestie
var cur = this.top.address()           // ptr<Node> ?
while (val n = cur) {
    total += n.val.value
    cur = n.val.next.address()
}
```

The cursor is a raw pointer, with the usual `ptr<T>` contract: the compiler does not check that the nodes outlive it. Checking that would need a lifetime solver, which Bestie does not have (`vision.md` Rule 5). A hand-written linked structure is low-level code and reads like it; `List<T>.linked` in `bestie.lib.collections` is the checked path.

To let a function write a value, declare it `var` and pass its address. To let a function only read it, take a `ptr<const T>` parameter: it accepts the address of a `var`, a `val`, and a `const` alike, because a `ptr<T>` converts to `ptr<const T>` by itself (§8.6). In generic code, where `T` may be a value type or a class, a `val x: T` gives a `ptr<const T>`, which is correct for both.

---

### 8.4 Dereferencing and Pointer Const-ness

Bestie has **no implicit dereferencing**. The pointee is always `p.val`. The address the pointer holds is `p.addr` (§8.4.2).

```bestie
val v = p.val      // pointee
p.val = 42         // write through (requires a writable pointee)
```

`p.val = x` replaces a whole value, so it needs a value type. A `class` object is never replaced as a whole; it is changed through its fields and methods, and `swap(p.val, q.val)` is refused for the same reason (§6.7).

**`p.val` is a place, not a copy.** `p.val.port` reads one field through the pointer, and `p.val.port = 9090` writes one field. Neither copies the whole `T`. A copy of the pointee happens only where a whole `T` is bound or passed by value — `val u = p.val` — and then the copy is visible in the source, as any other `val` copy is (§6.1). For a `class` there is no copy, so `val u = p.val` is a compile-time error; use `p` itself.

#### 8.4.1 Two axes — the C pointer-const matrix, in Bestie

C splits const across the pointer and the pointee (`int *`, `int * const`, `const int *`, `const int * const`). Bestie uses the two axes it already has. It does **not** invent a third spelling such as `const ptr<T>`:

| Axis | Bestie | What it freezes |
| ---- | ------ | --------------- |
| **Binding** | `var` / `val` / `const` | Can this **name** be rebound to a different address? |
| **Pointee** | `ptr<T>` / `ptr<const T>` | Can you **write through** the pointer? |

`val` / `var` / `const` on the binding is C's `* const` (the pointer variable). `const` inside `ptr<…>` is C's `const T *` (the memory pointed at).

| C | Bestie | Rebind `p`? | Write `p.val`? |
| - | ------ | ----------- | -------------- |
| `int * p` | `var p: ptr<int>` | yes | yes |
| `int * const p` | `val p: ptr<int>` | no | yes |
| `const int * p` | `var p: ptr<const int>` | yes | no |
| `const int * const p` | `val p: ptr<const int>` | no | no |

A `const` binding of a pointer is an address fixed at compile time: `const P: ptr<int> = ptr<int>.fromAddr(0x2000_0000)` (§8.7). Like `val`, it cannot be rebound, and it says nothing about the pointee.

```bestie
var x = 0
var y = 0

var p: ptr<int> = x.address()
p = y.address()     // ✅ rebind — var
p.val = 1           // ✅ write through — ptr<int>

val q: ptr<int> = x.address()
q = y.address()     // ❌ val binding cannot be rebound
q.val = 1           // ✅ pointee is still writable

var r: ptr<const int> = x.address()
r = y.address()     // ✅ rebind
r.val = 1           // ❌ ptr<const int> is read-through only

val s: ptr<const int> = x.address()
s = y.address()     // ❌
s.val = 1           // ❌
```

Adding pointee `const` is implicit. Dropping it requires `@trusted` (§8.8). Nested pointers apply `const` at each level independently (§8.6).

`val p: ptr<T>` freezes only the **binding**. It does not make the pointee read-only — that is `ptr<const T>`. There is no deeper per-binding freeze; `immutable` applies to types, not bindings (`immutability.md` §2, §8).

#### 8.4.2 The address word — `p.addr` and `p.toStr()`

`.val` is the pointee. It is not the address. In C, printing `p` prints the address and `*p` prints the value. Bestie keeps that split explicit:

| Expression | Meaning | Type |
| ---------- | ------- | ---- |
| `p.val` | pointee (C `*p`) | `T` |
| `p.addr` | the address `p` holds (C's pointer value) | `uint` |
| `p.toStr()` | that address as text | `own str` |
| `"${p}"` | interpolation uses `toStr()` — the address, not the pointee | `str` |
| `p.address()` | pointer **to `p`'s own slot** (C `&p`) | `ptr<ptr<T>>` for a `var p`, `ptr<const ptr<T>>` for a `val p` |

`uint` is pointer-sized (`uintptr_t` — `lang.md` §5.1). `p.addr` is the raw address word: usable in hex logs, FFI, and integer address math. It does not dereference and does not allocate.

```bestie
var x: int = 7
val p: ptr<int> = x.address()

p.val          // 7
p.addr         // e.g. 0x7ffc0100 as uint
p.toStr()      // "0x7ffc0100"  (0x prefix, hex, width = target.bits)
```

`p.addr` and `p.toStr()` are valid on both `ptr<T>` and `ptr<const T>` — reading the address is not a write through the pointer.

Do not confuse `p.addr` with `p.address()`: one is the word stored in `p`; the other is a pointer to that word. The inverse of `p.addr` is `ptr<T>.fromAddr(u)` (§8.7).

#### 8.4.3 Unaligned Access

`p.val` assumes the address satisfies `alignOf(T)` (§8.8). Data whose layout another program chose — network packets, file formats, protocol headers — puts values at any byte offset. For those, two operations read and write without that assumption:

```bestie
fun readUnaligned(): T              // any address; T must be copyable (§6.1)
fun writeUnaligned(v: T): void      // any address; forbidden on ptr<const T>
```

```bestie
val hdr = packet[3].address().cast<uint32>()     // offset 3: not 4-aligned
val len = hdr.readUnaligned()
```

On targets that load unaligned values in hardware (x86-64, ARM64), each is one ordinary load or store. On targets that do not, the compiler emits byte loads and shifts. The operation is the same; its cost per target is the compiler's to choose, and it is never a trap.

---

### 8.5 Pointer Arithmetic

Pointer arithmetic is two named operations. There is no `p + n`, `p - n`, `p++`, or `q - p`.

```bestie
fun offset(n: int): ptr<T>             // C: p + n   (n may be negative: p - n)
fun distanceFrom(base: ptr<T>): int    // C: p - base
```

```bestie
var buf : array<uint32>[8] = array<uint32>[8].fill(0)
val first: ptr<uint32> = buf[0].address()

val third = first.offset(2)            // two elements on — 8 bytes for uint32
third.val = 7                          // buf[2] == 7
val back  = third.offset(-1)           // buf[1]
val n     = third.distanceFrom(first)  // 2 — counted in elements, not bytes
```

Rules:

* `p.offset(n)` moves by `n * strideOf(T)` bytes — the array element distance, which includes `T`'s tail padding (`memory-layout.md` §3). `n` is counted in **elements**.
* `p.distanceFrom(base)` is the element count from `base` to `p`, negative when `p` is below `base`. Both pointers must have the same pointee type; mixing `ptr<T>` and `ptr<const T>` is allowed. Its result is meaningful only when both point into the same allocation — the same rule as pointer ordering (§8.7).
* Byte-granular movement is a cast to `ptr<byte>`: `p.cast<byte>().offset(k)` moves `k` bytes, and the type in the expression says so.
* The compiler enforces bounds when provable: compile-time-known safe offsets are accepted, and a statically provable out-of-bounds offset is a compile-time error. When not provable, responsibility is explicit on the pointer-using code.

#### 8.5.1 Why Not `+` and `-`

Operators lower to methods for user-defined types (`lang.md` §15.3), so `ptr<T>` could have had `+`. It does not, for four reasons:

1. **The unit would be invisible.** `p.addr + 4` is integer arithmetic in **bytes**. In C, `p + 4` is pointer arithmetic in **elements** — `4 * sizeof(T)` bytes. Allowing both puts two different units one `.addr` apart behind the same symbol. `p.offset(4)` names the operation, and the operation is documented to count elements.
2. **It is not arithmetic.** `+` in Bestie combines two values of the same kind (`Addable`). Pointer `+` would be `ptr<T> + int → ptr<T>` only; `int + ptr<T>` (which C accepts) and `ptr<T> + ptr<T>` mean nothing. A method has exactly the one signature that makes sense.
3. **It keeps raw memory searchable.** Moving a pointer is the point where bounds become the programmer's responsibility. `.offset(` and `.distanceFrom(` can be found with a search, like `@trusted`; `+` cannot.
4. **One spelling each** (`lang.md` §15). Bestie already chose `.address()` and `.val` over `&` and `*`. Arithmetic on the same pointer follows the same choice.

Most code never needs either operation: walking a buffer is `for (x in xs)` or indexing a `slice<T>`, both bounds-checked. Pointer arithmetic is for FFI, allocators, and data structures that genuinely address raw memory.

#### 8.5.2 Pointers and Slices

A pointer and a length are a slice. Two operations cross between them, so code that receives raw memory can return to bounds-checked code at once:

```bestie
fun toSlice(n: int): slice<var T>     // on ptr<T>
fun toSlice(n: int): slice<T>         // on ptr<const T>
fun base(): ptr<T>                    // on slice<var T>
fun base(): ptr<const T>              // on slice<T>
```

```bestie
foreign fun read(fd: int32, buf: ptr<byte>, n: uint): int

val got = read(fd, buf[0].address(), buf.length as uint)
process(buf[0].address().toSlice(got))     // checked from here on
```

Rules:

* `p.toSlice(n)` states that `n` elements of `T` start at `p`. The compiler cannot check this, as it cannot check a C length. Every access through the slice is bounds-checked against `n`.
* `n` must not be negative; `n == 0` gives an empty slice.
* A `slice<var T>` is exclusive (`types.md` §6): while it is live, no other path may write the same elements. `toSlice` on memory that another thread or process writes concurrently breaks that promise — use the pointer and `Atomic<T>` there instead (`api/ipc.md` §8.3).
* `s.base()` is the address of element 0. On an empty slice it is a non-zero address aligned to `alignOf(T)`, which must not be read or written through.

---

### 8.6 Pointer of Pointers and Const Propagation

A `ptr<T>` can point to any `T`, including another pointer. `ptr<ptr<T>>` is **not a special construct** — it is `ptr<U>` with `U = ptr<T>`. Nesting is arbitrary (`ptr<ptr<ptr<T>>>`), because a `ptr<T>` is itself a value (one machine word, no ownership — §4.2) and is therefore a valid pointee.

**Const-ness is independent at each level.** Each `const` qualifier applies to exactly one level of indirection:

| Type | Inner pointer slot | Final `T` |
| ---- | ------------------ | --------- |
| `ptr<ptr<T>>` | writable | writable |
| `ptr<ptr<const T>>` | writable | read-only |
| `ptr<const ptr<T>>` | read-only | writable |
| `ptr<const ptr<const T>>` | read-only | read-only |

**Dereferencing is explicit at every level** — Bestie never chases multiple hops implicitly:

```bestie
var p:  ptr<int>      = x.address()     // var: the slot p may be written
val pp: ptr<ptr<int>> = p.address()

val inner: ptr<int> = pp.val         // one hop  → the stored pointer
val value: int      = pp.val.val     // two hops → the int

pp.val.val = 42     // write through to the int   — requires the int level non-const
pp.val     = q      // rebind the inner pointer    — requires the outer level non-const
```

**`.address()` needs no new rule** — a pointer is a value type, so §8.3 applies with `T = ptr<...>`:

```bestie
var p: ptr<int> = ...
val pp = p.address()     // ptr<ptr<int>>          (var → writable slot)

val c: ptr<int> = ...
val cc = c.address()     // ptr<const ptr<int>>    (val → read-only slot, writable int)
```

**Adding `const` is implicit, from the outside in.** `ptr<T>` converts to `ptr<const T>` with nothing written. A deeper level may gain `const` only when every level outside it is `const` too:

| From `ptr<ptr<T>>` to | |
| --------------------- | --- |
| `ptr<const ptr<T>>` | ✅ |
| `ptr<const ptr<const T>>` | ✅ |
| `ptr<ptr<const T>>` | ❌ Compile-time error |

The last form is refused because it would let a program store the address of a `const` in the slot and then write through the original pointer. C and C++ programmers know the same rule for `const T**`.

**A pointer to a subclass converts to a pointer to its base** in the same way, on the outermost level only (§6.7).

**Pointer arithmetic** on a `ptr<ptr<T>>` strides by one machine word (`strideOf(ptr<T>)`), since the elements are pointers.

**`T ?` and the niche (`memory-layout.md` §11):** a `ptr<…>` is never the zero address (§8.7), so `ptr<T> ?` and `ptr<ptr<T>> ?` are each one word, with absent stored as zero. Only the outermost level is used; the inner pointer is an ordinary non-zero pointer value. A pointer whose target may itself be missing is `ptr<ptr<T> ?>`, which is also one word at each level.

---

### 8.7 Pointer Equality, Comparison, and the Zero Address

**Equality.** `ptr<T>` supports `==` and `!=`, comparing **raw addresses**. Two pointers are equal iff they hold the same address; pointee contents and provenance are not considered.

```bestie
val same = (p == q)      // true iff p and q hold the same address
```

**Ordering.** `<`, `<=`, `>`, `>=` are available and compare addresses numerically. Ordering pointers that derive from different allocations is permitted (this is the raw, low-level layer) but its meaning is the programmer's responsibility — only ordering within a single allocation or array is well-defined.

**The zero address.** Bestie has no `null` (see `fp.md` §4). **A `ptr<T>` is never the zero address.** This is part of the type, like `own T`: every pointer from `.address()` targets live storage, and every other way to make a pointer checks for zero or cannot produce it. A pointer that may be missing is `ptr<T> ?`, and zero is how it stores absent — one word, the same bits as a C pointer that may be `NULL` (`memory-layout.md` §11). There is no zero test on `ptr<T>`, because there is nothing to test.

**From an integer — `ptr<T>.fromAddr(u)`.** An address that does not come from a Bestie value — a fixed location on a board, an address a kernel or loader hands over — becomes a pointer with `fromAddr`. Whether zero must be handled depends on when the address is known, the same split as for range-constrained types (`lang.md` §6.2):

| `u` is | Result | Zero |
| ------ | ------ | ---- |
| a compile-time constant | `ptr<T>` | Compile-time error |
| known at run time | `ptr<T> ?` | Absent |

```bestie
const BOOT_INFO_ADDR: uint = 0x0009_0000
const BOOT_INFO: ptr<const BootInfo> = ptr<const BootInfo>.fromAddr(BOOT_INFO_ADDR)   // nothing to unwrap

fun attach(u: uint): void ! BootError {
    val table = ptr<PageTable>.fromAddr(u) ?: return BootError.NoPageTable            // u may be zero
    install(table)
}
```

A pointer made from a constant address is itself a compile-time constant, so it may be a `const` (`lang.md` §4.1). The address of a function or a module-level `val` is fixed later, by the linker; it may initialize a module-level `val`, but not a `const` (`freestanding.md` §6.2). Device registers need volatile access, which a plain `ptr<T>` does not give: map them as an `MmioRegion<T>` (`api/memory.md` §5).

`fromAddr` is the inverse of `p.addr` (§8.4.2): `ptr<T>.fromAddr(p.addr)` gives `p` back, as a present `ptr<T> ?`. It is an ordinary call; whether the address holds a `T` is the programmer's to uphold, as with every `ptr<T>`.

**A pointer is an address.** Bestie has no provenance model. Two pointers with the same address designate the same memory, however each was made; turning a pointer into an integer and back (`p.addr`, `fromAddr`) loses nothing. The optimizer takes aliasing facts only from what the language states — ownership, `val`, `const`, exclusive slices, and fields whose address no code takes — never from guessing where a `ptr<T>` came from (`compiler/codegen-advantages.md` §2.1). Code that computes the address of a field itself uses `offsetOf`, which counts as taking it.

**At the C boundary.** A C pointer that may be `NULL` is declared `ptr<T> ?` — in a `foreign fun` signature and in a `@repr(C)` field alike — and the bits pass through unchanged (`api/foreign.md` §8). A `foreign` declaration that says `ptr<T>` where C can produce `NULL` is a wrong declaration, like any other wrong `foreign` type.

---

### 8.8 Pointer Casting and Alignment

Reinterpreting a pointer as a different pointee type is a **raw reinterpretation**, written explicitly:

```bestie
val pb: ptr<byte>   = p.cast<byte>()     // view the raw bytes of the pointee
val pu: ptr<uint32> = pb.cast<uint32>()  // reinterpret those bytes as a uint32
```

Rules:

* `cast<U>()` changes only the pointee type — the address value is unchanged. It performs **no conversion** of the pointed-to bytes (unlike numeric `as` conversion in `types.md` §2.1).
* Casting to `ptr<byte>` is always permitted (every type is byte-addressable). `byte`-level access is the canonical way to inspect raw storage.
* **There is no `ptr<void>`.** A pointer to memory of unknown type — C's `void*` — is `ptr<byte>`, cast to the real type before use. A `void` value has no storage, so nothing has that address (`types.md` §8.5).
* **Atomic access to existing memory** is a cast: `p.cast<Atomic<T>>()`. `Atomic<T>` has the size of `T` (`lib/concurrency.md` §5), so this reaches a word that C code or another process laid out as a plain `T`. Its alignment may be stricter than `T`'s, so test with `p.isAligned<Atomic<T>>()` when the address is not known to satisfy it.
* Casting **to a stricter alignment** than the address satisfies is undefined on access; alignment is the programmer's responsibility. The required alignment of `T` is compile-time known, and `p.isAligned<U>(): bool` tests an address before a stricter cast.
* **A cast keeps `const`.** On a `ptr<const T>`, `cast<U>()` gives `ptr<const U>`. So do `offset`, `toSlice`, and every other operation that makes a pointer or a view from a pointer: none of them drops a `const`.
* **Removing `const`** is written out: `@trusted (p as ptr<T>)` on a `ptr<const T>`. Without `@trusted` it is a compile-time error. Ordinary code never needs it. It exists for memory that really is writable but arrived through a read-only type. Writing through it to a `const`, to a `val` of a value type, to a `val` field, or to an `immutable` object is undefined behavior, because the compiler relies on those never changing.
* **C declarations that forgot `const`** need no cast. When a C function only reads its argument, declare the parameter `ptr<const T>` in the `foreign fun`, whatever the header says (`api/foreign.md` §4.1).
* A reinterpret cast between unrelated pointee types is not, by itself, a compile-time error — it is the explicit low-level boundary — but statically provable misuse (e.g., access beyond a known size) is still rejected per §8.5.

---

### 8.9 Function Pointers

Code addresses are not `ptr<T>`. Bestie has no `ptr<fn(...)>`: the function-pointer types are themselves one word, and they are defined with the other callables in `fp.md` §6.

| Type | What it holds | Defined in |
| ---- | ------------- | ---------- |
| `fn(P) -> R` | A code address, Bestie calling convention | `fp.md` §6.3 |
| `foreign fn(P) -> R` | A code address, C calling convention | `fp.md` §6.6 |
| `fn[](P) -> R` | A code address and a context address — a view, not storable | `fp.md` §6.4 |

A named function, a local function, a non-capturing lambda, or an unbound method reference converts to `fn` directly, and to `foreign fn` when its signature is C-representable. There is no `.address()` step: the name *is* the pointer where one is expected. A capturing lambda has no single code address, so it converts to neither — pass it as `fn[]` or as a generic `F` (`fp.md` §6.5).

```bestie
val handlers: array<fn(Event) -> void>[] = { onOpen, onClose, onError }
val cb: foreign fn(int32) -> void = onSignalC
```

Rules:

* A function pointer is never the zero address. A pointer that may be absent is `fn(P) -> R ?` or `foreign fn(P) -> R ?`, still one word — C `NULL` maps to `absent` (`api/foreign.md` §8).
* `f.addr` is the address word as a `uint`, as `p.addr` is for a `ptr<T>` (§8.4.2). `==` and `!=` compare code addresses.
* Code is never written through a function pointer, and a function pointer has no `.val`, `.offset`, or `.cast`.
* Calling a `foreign fn` is a foreign call: the compiler trusts its declared type, as it trusts a `foreign fun` declaration.
* **Raw addresses to code.** `p.toCode<F>()` on a `ptr<T>` reinterprets a data address as code and yields an `F` that must be a `foreign fn` type. It is an ordinary pointer operation: that the address holds code with that signature is the programmer's to uphold. An integer address becomes code through `ptr<byte>.fromAddr(u)` first (§8.7). This exists for vector tables, run-time loaders, and JITs (`freestanding.md` §6.2).
* A function that cannot be called from Bestie code — an `export(interrupt)` handler (`freestanding.md` §5.2) — converts to no callable type. Its code address is `handler.addr`.

---

### 8.10 Interior Pointers (Pointer to a Field)

`.address()` may be taken on a field to obtain a pointer **into** an object's storage:

```bestie
class Server { var port: int; val own name: str }

val own s = Server.new(port: 8080, name: "prod")
val pp: ptr<int> = s.port.address()      // interior pointer at the port field's offset
pp.val = 9090                             // ✅ port is var

val np = s.name.address()                 // ptr<const str> — name is val
```

Rules:

* The result points at the field's storage slot, at the **compiler-chosen** offset of that field within the packed object (`memory-layout.md` §4). The offset is compile-time known for a given compiler and type; it is **not** the source declaration index.
* Const-ness follows §8.3: a pointer to a `val` field is a `ptr<const F>`, and so is a pointer to any field reached through a `ptr<const T>`. The type carries the restriction, so it still holds after the pointer is passed to another function.
* An interior pointer is valid only while the enclosing object is alive and not moved. If the object is freed or moved, the interior pointer dangles — programmer responsibility, identical to the ephemeral-address rule for value types (§10.1.2, §10.1.5).
* Interior pointers into a `value class` or other stack/inline value are ephemeral and must not be returned, stored, or sent across threads (§10.1.5).
* Pointer arithmetic from an interior pointer walks **in-memory** adjacency after packing, not source order. The compiler accepts compile-time-provable in-bounds offsets and rejects provable out-of-bounds (§8.5). Everything else is the programmer's responsibility.

---

### 8.11 Pointer Operations — Complete Reference

Every operation available on a `ptr<T>` value, in one place. This is the authoritative surface; changes to pointer behavior are made here.

| Operation | Result | Section | Notes |
| --------- | ------ | ------- | ----- |
| `x.address()` | `ptr<T>` / `ptr<const T>` | §8.3 | Pointer to a value. Writable exactly when the place is. On a `T ?` place, `ptr<T> ?`. |
| `ptr<T>.fromAddr(u)` | `ptr<T>` for a constant `u`; `ptr<T> ?` otherwise | §8.7 | Integer address to pointer. A zero constant is a compile-time error; a run-time zero gives absent. |
| `s.base()` | `ptr<T>` / `ptr<const T>` | §8.5.2 | First element of a slice. |
| `p.val` | `T` | §8.4 | Dereference (read). A place: `p.val.f` reads one field, no copy of `T`. On `ptr<const T>`, read-only. |
| `p.val = x`, `p.val.f = x` | — | §8.4 | Write the whole value, or one field. Forbidden on `ptr<const T>` and on `val` fields (§10.1.3). |
| `p.readUnaligned()` | `T` | §8.4.3 | Read at any address. |
| `p.writeUnaligned(x)` | — | §8.4.3 | Write at any address. Forbidden on `ptr<const T>`. |
| `p.addr` | `uint` | §8.4.2 | The address word `p` holds. Not a dereference. Valid on `ptr<const T>`. Inverse of `fromAddr`. |
| `p.toStr()` | `own str` | §8.4.2 | Hex address (`0x…`), width = `target.bits`. Interpolation of `p` uses this. |
| `p.address()` | `ptr<ptr<T>>` / `ptr<const ptr<T>>` | §8.6 | Address of the pointer's own storage slot: writable for a `var p`, read-only for a `val p`. |
| `p.offset(n)` | `ptr<T>` | §8.5 | Pointer arithmetic in elements; strides by `strideOf(T)` (`memory-layout.md` §3). Negative `n` moves back. Provable OOB is a compile error. |
| `p.distanceFrom(base)` | `int` | §8.5 | Element count from `base` to `p` (C `p - base`). Meaningful only within one allocation. |
| `p.toSlice(n)` | `slice<var T>` / `slice<T>` | §8.5.2 | `n` elements starting at `p`; bounds-checked from then on. |
| `p.cast<U>()` | `ptr<U>` / `ptr<const U>` | §8.8 | Reinterpret pointee type; address unchanged, no byte conversion, `const` kept. `cast<Atomic<T>>()` gives atomic access. |
| `p.toCode<F>()` | `F` | §8.9 | Reinterpret the address as a `foreign fn` type `F`. |
| `p.isAligned<U>()` | `bool` | §8.8 | True if the address satisfies `U`'s alignment. |
| `a == b`, `a != b` | `bool` | §8.7 | Address equality. A pointer is its address; there is no provenance. |
| `a < b`, `<=`, `>`, `>=` | `bool` | §8.7 | Address ordering; well-defined only within one allocation. |

There is no zero test: a `ptr<T>` is never zero, and a pointer that may be missing is `ptr<T> ?` (§8.7).

Const and provenance rules:

* No operation in this table removes `const`: applied to a `ptr<const T>`, each one that yields a pointer or a slice yields the read-only form. Only `@trusted (p as ptr<T>)` removes it. Adding `const` is implicit (§8.6).
* No operation in this table allocates, frees, or transfers ownership — `ptr<T>` is pure indirection (§4.2). Freeing is always an explicit, separate call by whatever owns the memory.
* `val q = p` duplicates the **address only**. To duplicate the object, write `p.val.deepCopy()` (`lib/utils.md` §7).

---

## 9. Runtime Resources

Runtime resources (files, sockets, etc.) are addressable:

```bestie
val own f = try openFile(path)
val p = f.address()   // ptr<const File>
```

Meaning:

* Pointer refers to the handle object
* Not the OS kernel resource
* Handle is read-only
* Mutation through pointer is forbidden

Equivalent to `FILE*` in C.

---

## 10. User-Defined Types and Layout

User-defined classes and structs:

* Have real layout
* Have stable memory identity
* Are fully addressable

```bestie
val own u = User.new()
val p = u.address()   // ptr<User>
```

Inlining rules ensure:

* No hidden pointers
* Predictable field layout
* Cache-friendly access

---

## 10.1 Class Kinds — Ownership, Addressability, and Pointer Rules

This section defines the complete relationship between class kinds and the memory model. It answers: which kinds can carry `own` fields, what `.address()` returns, what `ptr<T>` mutation is permitted, and how protocols interact with memory.

---

### 10.1.1 `own` and `ref` Field Rules per Class Kind

#### `ref` is one thing: a stored non-owning slot

`ref` is only the field / collection-element qualifier from §5.3. There is no second “local borrow” `ref`. Function-level sharing is `ptr<T>` (§6.3).

The compiler does **not** track the lifetime of a `ref` field. `freeDeep()` skips it. The object stored there must outlive the field — programmer responsibility.

---

#### `ref` as a field ownership qualifier (class fields only)

Declaring a field with `ref` as its ownership qualifier is the mechanism for expressing "this class borrows this object — someone else owns it and is responsible for freeing it."

```bestie
class Student {
    val own address: Address    // Student owns address — freed with Student
    val ref course: Course      // Student borrows course — NOT freed with Student
}
```

This is the foundational use case established in §2. `student.freeDeep()` frees `address` and skips `course`. The compiler does not track the lifetime of `course` — that is the programmer's responsibility (the Course must outlive the Student).

**`ref` field qualifiers are permitted only on heap-allocated reference-type class kinds.** They are forbidden on value types because:

* `value class` — value classes are fully independent copies. Adding a non-owning reference creates an external lifetime dependency that breaks copy safety. If you copy the value class, both copies point to the same object, and neither owns it — the original owner can free the object while both copies still hold the pointer.
* `data class` — deeply immutable means the entire object graph is stable and self-contained. A `ref` to an external mutable object breaks this guarantee — the referenced object could be freed or changed through another owner.
* `enum` payload — same reasoning as `value class`; payload variants have value semantics.

For value-type fields with no `own` or `ref` qualifier, the compiler always applies **copy semantics** — the value is embedded inline or copied by value. No ownership tracking is needed.

---

#### Ownership qualifier rules per class kind (full table)

| Class kind | `own` fields | `ref` field qualifier | `ptr<T>` fields |
| ---------- | ------------ | --------------------- | --------------- |
| `value class` | ❌ Copy would duplicate ownership | ❌ Breaks copy-safety and lifetime independence | ✅ Allowed (raw `ptr`) |
| `data class` | ✅ Deeply immutable types only; makes the class move-only (§4.4) | ❌ External ref breaks deep immutability | ✅ `ptr<const T>` only (raw `ptr`) |
| `enum` (tag-only) | ❌ No payload | ❌ No payload | ❌ No payload |
| `enum` (payload) | ✅ Makes enum move-only (§4.3) | ❌ Value-type semantics | ✅ Allowed (raw `ptr`) |
| `class` | ✅ | ✅ Non-owning field; not freed | ✅ Allowed (raw `ptr`) |
| `open class` | ✅ | ✅ Non-owning field; not freed | ✅ Allowed (raw `ptr`) |
| `abstract class` | ✅ | ✅ Non-owning field; not freed | ✅ Allowed (raw `ptr`) |

`ptr<T>` fields are always in the programmer's responsibility domain — the compiler enforces no ownership semantics on raw pointers. The class that holds a `ptr<T>` field is responsible for freeing the pointed-to memory through explicit `release()`, `free()`, or similar calls.

`data class` allows only `ptr<const T>` fields — not `ptr<T>` — because a mutable raw pointer field would allow mutation through the pointer, violating deep immutability.

---

#### Ownership qualifier requirement for reference-type fields

For fields whose type is a reference type (`class`, `open class`, `abstract class`), the `own` or `ref` qualifier is **required**. The compiler cannot determine freeing semantics from the type alone.

```bestie
class Team {
    val own leader: Employee       // ✅ required — Team owns this Employee
    val ref department: Department // ✅ required — Team borrows this Department
    val member: Employee           // ❌ compile-time error — ambiguous: own or ref?
}
```

For fields whose type is a value type (`value class`, `data class`, `enum`, primitives), no qualifier is needed — the value is always embedded inline.

**Text is the exception among value types.** `str` alone is a view, and a view cannot be stored in a `class` or a `data class`, so a text field there is always `own name: str` (`types.md` §3).

---

#### What `ref` does NOT mean

* It does NOT create a compile-time-tracked borrow
* It does NOT prevent the programmer from freeing the referenced object while the field still points to it — that is programmer responsibility
* It does NOT appear on function parameters — use `ptr<T>` to share or mutate the same object
* It does NOT produce a `ref T` type — the field's type is still `Course`. `ref` is a qualifier, not a type constructor.

---

### 10.1.2 `.address()` Return Type Rules

§8.3 gives the rule: the pointer can write exactly when the program could write the place directly. Applied to the class kinds:

| Kind | Bound with `var` | Bound with `val` |
| ---- | ---------------- | ---------------- |
| `class`, `open class`, `abstract class` | `ptr<T>` | `ptr<T>` — the object is not the binding |
| `immutable class` | `ptr<const T>` | `ptr<const T>` |
| `value class`, `data class`, `enum` | `ptr<T>` | `ptr<const T>` |

A `ptr<T>` to a `data class` or an `enum` can replace the **whole value**, as assigning to the `var` can. It cannot change one field: those are `val`, and §10.1.3 applies.

```bestie
// class — own binding → mutable pointer
val own user = User.new()
val p1 = user.address()          // ptr<User>

// class — to pass it read-only, take a ptr<const User>; ptr<User> converts
fun inspect(u: ptr<const User>) { ... }
inspect(p1)

// data class — the binding decides, as for every value type
var dt: DateTime = DateTime.new(...)
val p4 = dt.address()            // ptr<DateTime>
val at: DateTime = DateTime.new(...)
val p6 = at.address()            // ptr<const DateTime>

// value class — var binding → mutable pointer
var pt: Point = Point.new(1, 2)
val p5 = pt.address()            // ptr<Point>
```

**Ephemeral address warning for value types:**

Value types (`value class`, `data class`, primitives) live on the stack or inline within another object. Their `.address()` is valid only within the scope of the binding. If the binding goes out of scope or is moved, the pointer becomes dangling. This is not a compile-time error — it is programmer responsibility, consistent with all other `ptr<T>` usage. The compiler does not insert bounds checks or lifetime enforcement on `ptr<T>`.

---

### 10.1.3 Mutation Through `ptr<T>` — What Can Be Changed

Mutation through a pointer follows the **field's own declared mutability**, not just the pointer's const-ness.

**Rule: `ptr<T>` gives access governed by field mutability.**

```bestie
class Server {
    var port: int        // mutable field
    val own name: str    // immutable field
}

val own s = Server.new(port: 8080, name: "prod")
val p: ptr<Server> = s.address()

p.val.port = 9090    // ✅ allowed — port is var
p.val.name = "dev"   // ❌ compile-time error — name is val
```

**Rule: `ptr<const T>` forbids all mutation through the pointer, regardless of field mutability.**

```bestie
val p2: ptr<const Server> = p      // adding const is implicit

p2.val.port = 9090   // ❌ compile-time error — ptr<const T> forbids all writes
```

**`data class` through `ptr<T>`:** every field of a `data class` is `val`, so no field can be written through any pointer. A `ptr<T>` can still replace the whole value:

```bestie
var dt: DateTime = DateTime.new(...)
val p: ptr<DateTime> = dt.address()

p.val.date = Date.new(...)      // ❌ compile-time error — date is val in a data class
p.val = DateTime.new(...)       // ✅ the same as dt = DateTime.new(...)
```

**Methods follow the same rule.** A method that writes a field of `this`, directly or by calling another method that does, needs a receiver that may be written. A method that uses `this.address()` as a `ptr<T>` counts as one that writes, so a `const` cannot be lost on the way. Calling such a method through a `ptr<const T>`, or on a `val` of a `value class`, is a compile-time error that names the field it writes, or the place where the address is taken. Nothing is annotated: the compiler reads it from the method body, since dependencies are compiled from source (`modules-and-packaging.md` §13.2). For a `virtual` method, one overriding method that writes is enough.

```bestie
class Server {
    var port: int
    fun label(): own str = "server:${this.port}"
    fun moveTo(p: int) { this.port = p }
}

fun show(s: ptr<const Server>) {
    println(s.val.label())       // ✅ only reads
    s.val.moveTo(81)             // ❌ compile-time error — moveTo writes 'port'
}
```

`const` is shallow, as in C (`immutability.md` §2). It covers the value the pointer reaches, including its inline fields. An object that a `class`-typed field refers to is a separate object, with its own rule. For protection all the way down, use an `immutable class`.

**`virtual` type word and tag:** The hidden 32-bit type word at offset 0 of a `virtual` hierarchy object, and the tag of a closed hierarchy (`memory-layout.md` §7–§8), are **never user-accessible**. They do not appear as field names, cannot be read, and cannot be overwritten through any typed pointer, including `ptr<OpenClass>`. Overwriting them through `ptr<byte>` and raw offsets is possible (it is raw, low-level code) but is the programmer's exclusive responsibility.

---

### 10.1.4 Protocols and Memory

Protocols are **zero-cost compile-time abstractions**. They have no memory footprint of their own.

**Static protocol dispatch (default):**

A variable declared as a protocol type stores the concrete object directly, with the concrete object's layout. The protocol type is a compile-time view — not a separate allocation, not a fat pointer.

```bestie
val own p: Printable = Circle.new(radius: 5)
// p stores a Circle — layout is Circle's layout
// no boxing, no fat pointer, no vtable in p itself
```

The concrete type must be statically known at the point of assignment. This means:

* `val own p: Printable = Circle.new()` — ✅ concrete type is known at compile time
* `fun show(p: ptr<const Printable>)` — ✅ compiled once for each concrete type it is called with, like a generic function. A plain `p: Printable` accepts only copyable types (§6.1)
* `val ref target: Printable` as a field, or `List<own Printable>` — ❌ a protocol cannot be stored (below)

`.address()` on a protocol-typed variable resolves to the concrete type's pointer:

```bestie
val own p: Printable = Circle.new(radius: 5)
val addr = p.address()   // ptr<Circle> — Circle is a class, and the concrete type is known at compile time
```

**A protocol is a constraint, not a storage type.** It says what a type can do. It does not say how large a value is or which function a call runs, so nothing can be laid out from it alone. It may therefore stand only where the compiler knows the concrete type:

| Place | Allowed | Why |
| ----- | ------- | --- |
| Constraint: `<T impl Printable>` | ✅ | `T` is the concrete type |
| Parameter: `p: ptr<const Printable>` | ✅ | The function is compiled for each type it is called with. Not in a `virtual` or `abstract` method (`oop.md` §6.1) |
| Local or module-level binding with an initial value | ✅ | It has the type of that value, and keeps it: a `var` accepts only the same type later |
| Result of a method that a protocol asks for, such as `fun iterator(): Iterator<T>` | ✅ | The body of each implementation has one concrete result type (`oop.md` §4). A `virtual` or `abstract` method cannot have such a result, because its overrides could differ |
| **Field**, with `own`, `ref`, `ptr`, or none of them | ❌ | A class is laid out and compiled once |
| **Element, payload, or type argument that is stored**: `List<own Printable>`, `array<Printable>[4]`, a payload of an `enum`, a part of a tuple | ❌ | The same |

A `sealed protocol` (`oop.md` §12.2) is no exception: its types are known, but a value of one carries no tag.

**To store one**, choose between two forms that already exist:

```bestie
// 1. A type parameter: the class is compiled for each type, and every call is direct
class LineWriter<S impl Writer> {
    val own sink: S
}

// 2. An abstract class: the class that stores it stays one type
abstract class UserRepository {
    abstract fun find(id: int): own User ?
}
class UserService {
    val ref users: UserRepository        // one pointer
}
```

| | Type parameter | `abstract class` |
| - | -------------- | ---------------- |
| Call | Direct, can be inlined | `virtual`; direct where only one implementation can be reached (`memory-layout.md` §7.3) |
| Cost | One compiled copy for each type | The type word or tag, 1 to 4 bytes in each stored object |
| Different types in one collection | No | Yes |
| Whoever stores the class | Names the type parameter too | Changes nothing |
| Suits | Wrappers, containers, inner loops | Services, repositories, plug-in points |

A class has only one base. A class that already has one, or that comes from another package, is put behind a small class of your own that extends the abstract class and passes the calls on.

```
error: 'users' cannot have the type 'UserRepository': a protocol cannot be stored
       to keep 'UserService' one type, make 'UserRepository' an abstract class
       to fix the type for each 'UserService', write 'class UserService<R impl UserRepository>'
```

**Dynamic dispatch via `virtual`:**

When dynamic dispatch is needed (elements of different concrete types), use `virtual` methods and an `open class` hierarchy. The type word lives inside the object (`memory-layout.md` §7), not in a separate indirection layer. There is no fat-pointer protocol mechanism in Bestie.

**Protocols have no fields, no size, no allocation.**

---

### 10.1.5 `value class` — Addressability Caution

`value class` is designed for inline embedding and stack use. Calling `.address()` on a `value class` is valid but carries the following restrictions:

* The returned pointer is valid only within the scope of the binding — it is **not safe** to return, store in a field, or pass across thread boundaries
* If the binding is a function parameter passed by value, `.address()` gives the address of the local copy — not the caller's storage
* Assigning to the binding after taking its address does **not** invalidate the pointer (the address of the storage slot is stable within the scope), but the content at that address changes immediately

```bestie
fun bad(p: Point): ptr<Point> {
    return p.address()    // ❌ compile-time error — returning ptr to local value type
}

fun ok(p: Point) {
    val addr = p.address()    // ✅ valid within this scope only
    use(addr)
}
```

`own` fields are forbidden on `value class`, so there is never an ownership complication from taking an address of a `value class` field.

---

## 11. Collections and Memory

### 11.1 Collection Ownership

Collections own their elements **only if element type is `own T`**.

```bestie
val own users: List<own User> = {}
```

* `users.freeDeep()` frees all users
* `users.free()` frees only the container

**Reading** an element never copies an object and never takes it away: a method that looks at one gives a `ptr<User>`, or a `str` for an `own str`. A method that takes one out moves it to the caller (`lib/utils.md` §2.4).

Text follows the same rule. A collection is a `class`, so it cannot hold views: names are kept in a `List<own str>`, and `Map<own str, int>` owns its keys. Lookups take a plain `str`, so looking something up never allocates.

---

### 11.2 Copying Collections

A collection **always owns its backing buffer**, regardless of element type. Two consequences follow from the core ownership rules (§5.1 — ownership transfer must be explicit) and the no-hidden-allocation pillar:

* Bare assignment `val b = a` of an existing collection is **never** a silent copy (that would be a hidden O(n) allocation) **nor** a silent move (moves must be explicit).
* Duplicating or transferring a collection is therefore always **explicit** — `move`, `copy()`, or `deepCopy()`.

| Operation on a collection `a` | Result |
| ----------------------------- | ------ |
| `val b = a` | ❌ compile-time error — choose `move`, `copy`, or `deepCopy` |
| `val own b = move a` | ownership transferred; `a` becomes invalid; no allocation |
| `a.copy()` | new container; behavior per element kind (below) |
| `a.deepCopy()` | new container; owned elements recursively duplicated |

What `copy()` / `deepCopy()` do, per element kind:

| Element kind | `a.copy()` | `a.deepCopy()` |
| ------------ | --------- | ------------- |
| value elements (`List<int>`) | new buffer, elements copied | identical to `copy` |
| reference-type elements (`List<ref T>`) | new buffer, **same handles** (aliased; list does not own) | same |
| ownership (`List<own T>`) | ❌ forbidden (would duplicate ownership) | new buffer, **each element deep-copied** |
| raw pointers (`List<ptr<T>>`) | new buffer, **same addresses** (aliased) | same (raw pointers not followed) |

```bestie
val own a: List<int> = {1, 2, 3}

val b = a                // ❌ compile-time error — collection owns its buffer
val own c = a.copy()     // ✅ explicit independent duplicate (allocation is visible)
val own d = move a       // ✅ transfer; a is now invalid

val own o: List<own User> = ...
val own q = o.deepCopy() // ✅ new container; each User deep-copied
val own r = o.copy()     // ❌ forbidden — would duplicate ownership of elements
```

Duplication semantics are defined in full in `lib/utils.md` §7. Note that for `List<ptr<T>>`, `copy()` produces a new buffer holding the **same addresses** — the container is duplicated, the pointees are aliased, because `ptr<T>` carries no ownership (§4.2).

---

### 11.3 Immutable & Concurrent Variants

```bestie
val own l : List<int>.immutable = ...
```

Rules:

* Immutable collections may be shared across threads
* No mutation APIs
* Compile-time enforced

---

### 11.4 Containers of Pointers

Any collection may hold raw pointers as elements — `array<ptr<T>>`, `List<ptr<T>>`, `Map<K, ptr<V>>`, and so on — because `ptr<T>` is a value-type element (one word — §4.2). Nesting (`array<ptr<array<int>>>`) and const element forms (`array<ptr<const T>>`) are equally valid.

**A pointer-element container owns nothing it points through.** `ptr<T>` carries no ownership, so the container is responsible only for its own backing buffer. This is the decisive difference from owning and borrowing element kinds:

| Element type | What the container owns | `freeDeep()` | Copy semantics |
| ------------ | ----------------------- | ------------ | -------------- |
| `List<own T>` | the elements | frees buffer **and every element** | move-only (no copy) |
| `List<ref T>` | nothing (non-owning handles) | frees buffer only — **elements are never freed** | shallow copy (aliasing) allowed |
| `List<ptr<T>>` | nothing (raw addresses) | frees buffer only — **pointees are never freed** | shallow copy (aliasing) allowed |

Consequences, all in the explicit low-level domain:

* **Freeing pointees is manual.** `freeDeep()` on a `List<ptr<T>>` behaves like `free()` with respect to the pointees — it reclaims the backing buffer, not the pointed-to memory. To free the targets, iterate and release each explicitly **before** freeing the container.
* **Copying aliases.** `val b = a` on a `List<ptr<T>>` is a shallow copy: `a` and `b` hold the **same addresses**. This is permitted (unlike `List<own T>`, which is move-only — §11.2) and is intentional — it matches C-style pointer arrays. The programmer must not free through one alias while the other is still in use.

```bestie
var arr: array<ptr<Node>>[4] = ...

val n0: ptr<Node> = arr[0]      // a copy of the stored address
arr[0].val.value = 9            // write through to the pointee (ptr non-const)
arr[0] = other                  // replace the stored pointer (arr is var)
```

**Concurrency.** A container of `ptr<T>` shared across threads is programmer-owned: the compiler provides no data-race protection on raw pointers (§14), unlike `own` / `ref` element containers. The `concurrent` variant guards only the container's own structure; the pointees remain unguarded.

**Value- / data-class elements that hold pointers** follow the field rules of §10.1.1: a `List<C>` whose `data class C` has a `ptr<const T>` field is fine; a mutable `ptr<T>` field inside a `data class` is rejected.

---

## 12. Where an Object Lives

`Type.new()` makes an object, and the program decides who owns it and when it is freed. **Where its bytes lie** is the compiler's choice, and it avoids the heap wherever ownership shows that the heap is not needed. Three rules do that. They never add a cost, and a program cannot tell the difference, except by its speed.

| The object is | Its place |
| ------------- | --------- |
| Created by a class for its own `val own` field | Inside the owner (`memory-layout.md` §5.1) |
| Created and freed in one function | On the stack (§12.1) |
| Returned by a function that created it | Where the caller wants it (§12.2) |
| Anything else | On the heap |

A value type is always in place: in a register, on the stack, or inside what holds it.

### 12.1 Objects That Live in One Function

```bestie
fun countWords(text: str): int {
    val own seen = Set<own str>.new()        // the set object: on the stack
    defer seen.freeDeep()
    for (w in text.splitWhitespace()) { seen.add(w.toStr()) }
    return seen.size()
}
```

An object bound to a `val own` local lies on the stack when the function that creates it also frees it on every path, and never gives it away: no `move`, no return, no consuming method (`oop.md` §9.1.1). A `var own` local can be reassigned or used in `swap`, which would let the object leave through another name, so its object is on the heap.

* **Pointers to it do not matter.** Ownership says when the object ends, and a pointer that is used after `free` is wrong wherever the object was. So the rule needs no search for escaping pointers. It is a look at one function, and works the same in every build mode.
* **What the object owns is not affected.** The buffer of a list is on the heap, because its size is known only at run time.
* **There is a limit**, so that stacks stay small: together, the objects placed this way in one function take at most 1/16 of the target's `stack-frame-warn` (`freestanding.md` §8), which is 1 KiB on hosted targets by default. Objects are placed in the order in which they are written, and one that does not fit goes to the heap.
* An object created in a loop uses the same place in every round.
* On a freestanding target without an allocator, `new()` stays a compile-time error (`freestanding.md` §3.4), also where this rule would apply. Whether a program compiles must not depend on a size limit.

### 12.2 Objects That Are Returned

```bestie
fun loadUsers(path: Path): own List<own User> ! IoError {
    val own users = List<own User>.new()
    errdefer users.freeDeep()
    …
    return users
}
```

When every object that a function returns is one it created itself, the caller can say where to build it. A caller that would place the object on its own stack (§12.1) passes the address, and the function builds the object there. No allocation is made, and nothing is copied on the way back.

* The compiler records this with the function, as it does the views it returns (`types.md` §6). Callers in other modules see it too.
* It applies where the called function is known. A call through a `virtual` method or an `fn` returns an object from the heap.

---

## 13. What the Compiler Checks vs. What It Does Not

There is no local-borrow checker, no `val r = ref x`, and no `from` annotation. `ref` is a stored-slot qualifier (§5.3), not a scoped borrow.

The compiler **does** enforce:

| Rule | How enforced |
| ---- | ------------ |
| `class` is not copyable | Type system — pass `own T` or `ptr<T>` (§6.1) |
| An object is not freed, moved, or replaced through a pointer to it | Type system (§6.3, §6.7) |
| An object is owned as a base only when it carries its type | Type system (§6.7) |
| A pointer taken with `x.address()` is not used after `x` is freed, within one function | Same flow analysis as `move` (§6.8) |
| `own` is discharged exactly once in safe ownership code | Ownership accounting |
| `own` cannot be implicitly shared across threads | Type system — `move` or explicit `ptr` |
| `slice<T>` and `str` cannot be stored in an object on the heap or outlive their source | Type system — see `types.md` §3, §6 |
| A view returned by a function does not outlive the argument it came from | Recorded for each function, like an inferred error set (`types.md` §6, *Returning a View*) |
| `fn[](P) -> R` cannot be stored in a field or outlive the callable it views | Type system — the same view rules (`fp.md` §6.4) |
| `ptr<T>` arithmetic that is statically out of bounds | Compile-time reject when provable |

The compiler **does not** enforce:

* That a `ref` field still points at a live object — programmer responsibility
* That a `ptr<T>` is in-bounds or still valid — programmer responsibility (it is never the zero address, §8.7)
* Aliasing of two `ptr<T>` to the same object — programmer responsibility, same as C

`slice<T>`, `str`, and `fn[](P) -> R` are the three fat views with a compiler-checked lifetime, and they follow one set of rules: none can be stored in an object on the heap, and none can outlive what it views. A tuple, an optional, a local array, an `enum`, a lambda, or a `value class` that holds one is itself a view and follows the same rules (`types.md` §6). Everything else that needs "look at this object without owning it" at a call boundary is `ptr<T>` — raw, explicit, programmer-owned.

This is not as strict as Rust’s exclusive `&mut` model. It is safer than C on the `own` axis (no use-after-move, no forgotten `free` in safe ownership code) and as explicit as C on the `ptr` axis.

---

## 14. Concurrency Rules

* `own` values cannot be implicitly shared — transfer with `move`, or share the address with `ptr<T>`
* A `ref` field is not a thread-safe handle. Sharing the object it names across threads is done with `ptr<T>`, and that is programmer-owned
* `ptr<T>` may cross thread boundaries; races, dangling, and lifetime are programmer-owned

These rules ensure deterministic `own` accounting. They do **not** promise data-race freedom for `ptr<T>` sharing. See `concurrency.md`.

---

## 15. The Explicit Low-Level Boundary

Bestie exposes low-level operations directly instead of hiding them. This boundary marks where compiler-proven guarantees hand off to programmer-upheld invariants — it is **not** a danger zone, and it is **not** a place you should feel you don't belong.

This boundary includes:

* Raw pointers and pointer arithmetic
* Manual deallocation
* FFI boundaries

Contract:

* Low-level power is explicit in source code
* Ownership is never inferred from pointers
* The compiler rejects statically provable misuse
* Non-provable invariants remain the programmer's explicit responsibility

There is deliberately **no `unsafe { }` block**. Wrapping these operations in a block named "unsafe" would tell the engineer they are doing something illegitimate — but on Bestie, direct memory work is a first-class part of the language, used the same way by systems and backend code alike. The boundary is made visible through the operations themselves (`ptr<T>`, `.address()`, `@trusted`, manual `free`) and through `@trusted`, which is searchable and reviewable. You mark intent, not guilt.

---

## 16. FFI Pointer Rules

When interacting with foreign systems:

### Borrowed pointer (do NOT free)

```bestie
val p = os.getBuffer()
```

### Owned pointer (caller must free)

```bestie
val p = c.malloc(128)
c.free(p)
```

FFI APIs must document pointer ownership explicitly.

---

## 17. What This Model Rejects

Explicitly rejected designs:

* Garbage collection
* Implicit reference counting
* Arena sublanguages
* `unsafe { }` blocks — low-level work is first-class, not a quarantined mode (see §15)
* Borrow inference complexity
* Runtime lifetime tracking
* Lifetime parameters in type fields

---

## 18. Object and Tag Layout

The concrete in-memory layout of every class kind — field placement, size vs. stride, the 32-bit type word of `virtual` hierarchies, sealed and enum tags, niches, and the header-free sized allocator — is specified in **`memory-layout.md`**. IR and codegen must honor it.

---

## 19. Summary

Bestie’s memory and ownership model is:

* Explicit, not magical
* Ownership-driven, not GC-driven
* Pointer-friendly, not pointer-hiding
* Deterministic, not runtime-driven
* Safe by default, with first-class explicit low-level control — no `unsafe` block, no second-class corner

`own` answers **who frees** (stored slots, and move at the call boundary)
`ref` answers **who does not free** (stored slots only — fields and collection elements)
`ptr<T>` answers **where in memory** (the same object, at calls and across threads)
`slice<T>`, `str`, and `fn[]` are the three fat views — none can be stored in an object on the heap or outlive what it views

`ptr<T>` composes freely — it **nests** (`ptr<ptr<T>>`, with per-level const), lives **in containers** (`array<ptr<T>>`, which own nothing they point through), and **casts** (`cast<U>()`, `@trusted` to drop const) — always as raw, unowned, explicit indirection. Pointer-of-pointers, pointer elements, pointer casts, and interior pointers are all the same single primitive used compositionally, never new machinery. Function pointers are the one-word callables `fn` and `foreign fn` (§8.9).

Memory is not managed *for* the developer.
Memory is managed **with** the developer — explicitly, safely, and predictably.

Nothing more.
Nothing less.
