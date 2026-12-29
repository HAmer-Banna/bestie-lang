# Bestie Language — Object-Oriented Programming (OOP)

This document defines **Object-Oriented Programming in Bestie**.

OOP in Bestie is:

* Explicit
* Compile-time driven
* Static by default
* Dynamic only when explicitly requested
* Memory-aware
* Concurrency-safe for ownership-validated code paths

Bestie treats OOP as a **controlled toolset**, not a dominant paradigm.

---

## 1. Core OOP Philosophy

Bestie explicitly rejects:

* Implicit dynamic dispatch
* “Everything is an object”
* Inheritance-heavy hierarchies
* Runtime polymorphic surprises

Bestie enforces:

* Static dispatch by default
* Explicit polymorphism
* Ownership-aware object graphs
* Deterministic memory layout
* Compile-time resolvable semantics

**Golden Rule:**
If behavior can be resolved at compile time, it **must** be resolved at compile time.

Any OOP feature violating this rule is excluded from the **core language**.

Bestie guarantees the best memory layout.

---

## 2. Polymorphism Model (Binding First)

Bestie supports **both static and dynamic polymorphism**, but they are **explicitly separated**.

Three forms exist:

### 2.1 Overloading (Static)

```bestie
fun draw(x: int)
fun draw(x: Point)
```

* Resolved entirely at compile time
* No runtime cost

**How a call chooses.** The steps are few, and nothing is scored or weighed:

1. Take every function of that name that is visible at the call.
2. Keep those that **fit**: each argument matches its parameter, by position or by name, and each parameter without an argument has a default. An argument matches when it has the parameter's type, or converts to it by one of the conversions that need no syntax: `T` to `T ?`, `own str` to `str`, `ptr<T>` to `ptr<const T>`, a pointer to a subclass to a pointer to its base, a function to a callable type (`fp.md` §6.2).
3. If both generic and other functions are left, drop the generic ones. This is how a special case is written for one type.
4. If one of those left takes every argument **without a conversion**, it is called. So a `ptr<T>` picks the `ptr<T>` form of `toSlice` over the `ptr<const T>` form (`memory.md` §8.5).
5. Otherwise exactly one must be left. None or several is a compile-time error that lists them.

**A number literal is an `int` or a `float` first.** `draw(5)` calls `draw(x: int)` when that exists, even next to `draw(x: int64)`. Only when no function takes the default type does the literal try the others.

```bestie
fun log(value: int64)
fun log(value: int32)
fun <T impl Printable> log(value: T)

val n: int32 = 7
log(n)                 // log(int32): it fits, and it wins over the generic one
log(7)                 // the generic one, with T = int: a literal is an int first
log(7 as int64)        // log(int64)
```

* The result type takes no part. Two functions that differ only in their result, their error set, or their parameter names cannot both be declared.
* A lambda whose parameter types are left out fits any callable parameter with the same number of parameters. The other arguments must decide.
* For a `virtual` method, this choice is made at compile time from the declared type. The object's own type then selects the override.
* The same rules choose a constructor (§11.5) and an extension function (`fp.md` §11).

If a call is ambiguous, the functions probably do different things. Give them different names.

---

### 2.2 Static Protocol Polymorphism (Default)

* Compile-time dispatch
* No vtables
* No RTTI
* Zero runtime cost

This is **early binding**.

---

### 2.3 Dynamic Polymorphism (Explicit)

* Requires `virtual`
* `override` mandatory on every overriding method
* Method tables are generated only for `virtual` hierarchies that other modules can extend
* `virtual` hierarchies that are sealed, or stay inside their module, use a compact tag and direct dispatch instead (`memory-layout.md` §8)
* Dispatch happens at runtime

This is **late binding**, and is **opt-in only**.

---

## 3. Class Kinds

Bestie has one class keyword with semantic modifiers.
Bestie supports **multiple explicit class shapes**, each with strict guarantees.

---

### 3.1 data class

**Purpose:**

* Pure data aggregation
* Structural equality
* Domain modeling

**Properties:**

* Fields only — all fields are `val`, always
* Deeply immutable — no mutable state anywhere in the graph
* No identity semantics
* No inheritance
* No virtual methods
* Always thread-safe

```bestie
data class User {
    id: int
    own name: str
}
```

**Rules:**

* All fields are implicitly `val` — `var` fields are **forbidden**
* Fields holding collections must use the `immutable` variation (`List<T>.immutable`, `Map<K,V>.immutable`)
* Text is held as `own name: str`. A `data class` with an `own` field is moved instead of copied; one without is copied (`memory.md` §4.4)
* Cannot be open or inherited
* Cannot declare `protected` members
* Inner classes must be `private value class` only
* Cannot use `ext`
* May use `impl` with protocols (static dispatch only)

**Construction:**

* Always receives a compiler-generated memberwise `init()` (see section 11.4)
* `init()` may not be fallible — `.new` on a `data class` cannot return `!`. A named `init`, such as `init parse(text: str): ! ParseError`, may (§11.12)
* `virtual` calls in `init()` are impossible (no virtual methods permitted)
* Declaring an explicit `init` replaces the generated one; visibility on that `init` restricts construction (§11.8)

If you need mutable fields, use a regular `class` instead.

---

### 3.2 value class

**Purpose:**

* Lightweight, inlineable objects
* Zero or near-zero overhead

**Properties:**

* No identity
* Copy-by-value
* No inheritance
* No virtual dispatch

```bestie
value class Point {
    x: int
    y: int
}
```

**Rules:**

* Cannot contain `own` fields
* May hold a view, such as `text: str` or a `slice<T>`. The type is then a view itself (`types.md` §6)
* Cannot be open
* Inner classes forbidden

**Construction:**

* Always receives a compiler-generated memberwise `init()` (see section 11.4)
* No `super.init(...)` — `value class` cannot use `ext`
* Because `own` fields are forbidden, no ownership drops are emitted for partial init failure
* Laid out inline when used as a field of another class (see section 11.9)

---

### 3.3 enum

**Purpose:**

In Bestie, `enum` is one core shape with two declaration forms:

```bestie
enum WeekendDays {
    Friday,
    Saturday
}
```

For richer cases, the same `enum` keyword supports payload variants, generics (`<T>`), and protocol `impl` (static dispatch only):

```bestie
enum Status<T> {
    Active(T),
    Disabled(str)
}
```

* Closed sets of values
* Compile-time exhaustiveness
* Value-type semantics by default

**Rules:**

* No inheritance
* No `ext`
* No mutable state
* No hidden heap allocation requirement
* A variant may own its payload, as in `Ready(own Buffer)`. The enum is then moved, not copied (`memory.md` §4.3), and `switch (move x)` takes the payload out (`lang.md` §24.7)
* Tag-only enums lower to compact integer tags
* A payload type may be `void`: `Status<void>.Active(void)` is a variant with an empty payload (`types.md` §8.5)
* Always thread-safe

#### Explicit Discriminants

A tag-only `enum` may pin each variant's integer value. This is required whenever the value crosses a boundary Bestie does not control — a C header, a wire format, an on-disk record, a hardware register:

```bestie
enum Errno as int32 {
    Ok            = 0,
    NotFound      = 2,
    PermissionDenied = 13,
    Interrupted   = 4
}

enum HttpStatus as uint16 {
    Ok       = 200,
    NotFound = 404,
    Teapot   = 418
}
```

Rules:

* `as T` names the underlying integer type. Without it the compiler chooses the smallest type that fits (`memory-layout.md` §9.1) and no discriminant may be written.
* With `as T`, every value must be a compile-time constant in `T`'s range, and every variant must have one — partial assignment is a compile-time error, because implicit "continue from the last one" is exactly the C rule that makes reordering a silent break.
* Values need not be contiguous or ascending. **Duplicates are a compile-time error** — two names for one value would break exhaustive `switch` and round-tripping.
* `e as T` yields the discriminant. The reverse is checked and fallible: `try (n as Errno)` returns `! RangeError` for an unlisted value. There is no unchecked integer-to-enum conversion outside `@trusted`.
* Explicit discriminants apply to **tag-only** enums. A payload variant has no single integer value; for a tagged union with a fixed wire tag, model the tag as its own `enum as T` field.
* The written values are part of the type's contract. Reordering variants does not change them — that is the point.

Without `as T`, tag values are compiler-assigned and stable only within a compilation unit (`memory-layout.md` §15); do not persist or transmit them.

#### Enum Members

An `enum` may declare `const` values and methods, since neither introduces mutable state:

```bestie
enum Direction {
    North, South, East, West

    const COUNT: int = 4

    fun opposite(): Direction = switch (this) {
        case Direction.North => Direction.South
        case Direction.South => Direction.North
        case Direction.East  => Direction.West
        case Direction.West  => Direction.East
    }
}
```

Rules:

* Methods are statically dispatched, follow ordinary method rules, and may not be `virtual`
* Fields are forbidden — a `const` is a compile-time value in the type's namespace, not per-instance storage
* `this` is the enum value; for a payload variant, match on it to reach the payload
* Type-level members follow section 13

There is deliberately no built-in `values()`, `name()`, or `ordinal()`. Each would either require runtime metadata (which core does not emit) or bake a reflection-shaped API into a sealed layer. An exhaustive `switch` covers the cases `name()` is normally used for, and `enum ... as T` covers `ordinal()`. A `values()`-style listing over a closed set is a `bestie.lib` concern.

---

### 3.4 class

**Purpose:**
Standard object with identity

```bestie
class File {
    own path: str
}
```

**Properties:**

* Closed by default
* Static dispatch
* A `class` can be a subclass, but not an inheritance root
* May use `ext` with an `open class` or `abstract class` base
* May use `impl` with one or more protocols

**Construction:**

* Receives a compiler-generated memberwise `init()` if none is declared (see section 11.4)
* If using `ext`, every `init()` must call `super.init(...)` exactly once, optionally preceded by a `this`-free prologue (see section 11.3)
* May have fallible `init()` returning `! ErrorSet` (see section 11.6)
* `virtual` calls inside `init()` are a compile-time error (see section 11.7)

---

### 3.5 open class

**Purpose:**
Explicit inheritance root, explicit polymorphic intent

```bestie
open class Shape {
    virtual fun area(): int
}
```

**Rules:**

* Must be explicitly marked `open`
* Virtual methods must be explicitly marked `virtual`, and cannot be generic (§6.1)
* `override` mandatory on every overriding method
* Single inheritance only

**Construction:**

* `init()` follows standard rules (see section 11)
* Subclasses must call `super.init(...)` exactly once in every `init()`, optionally preceded by a `this`-free prologue (see section 11.3)
* `virtual` methods must not be called from `init()` — the derived subclass is not yet initialized (see section 11.7)

**Warning — unsubclassed `open` within module:**

An `internal open class` with no subclasses anywhere in the module triggers a **compiler warning**:

```
warning: 'Shape' is declared open but has no subclasses — consider removing 'open'
```

The intent is to discourage the habit of marking classes open preemptively ("just in case we need to subclass it later"). `open` is a deliberate design decision, not a default safety net.

`public open class` and `protected open class` do **not** trigger this warning — external modules or subclasses within the hierarchy may extend them, and the compiler cannot know at module compile time.

---

### 3.6 abstract class

**Purpose:**

* Partial implementation with shared logic
* A contract whose implementations are **stored**: a repository, a middleware, a plug-in. A protocol cannot be the type of a field (`memory.md` §10.1.4)

**Rules:**

* May contain abstract methods
* Cannot be instantiated
* Follows all open class rules

**Construction:**

* May declare `init()` with shared initialization logic
* `abstract class` `init()` is only reachable via `super.init(...)` from a concrete subclass
* Constructing an abstract class (`T.new(...)`) is a compile-time error — instantiation is forbidden

---

`data class`, `value class`, `enum`, and `immutable class` cannot use `ext`.
They may use `impl` with protocols, but only statically dispatched protocol methods are allowed.

---

## 4. Protocols (Behavior Contracts)

Protocols define **behavior only**, not state.

```bestie
protocol Printable {
    fun print(): own str
}
```

**Rules:**

* No fields
* Methods only, plus named constructors that the implementing type must provide (§11.12)
* A method whose result is a protocol, such as `fun iterator(): StreamIterator<T, E>`, is implemented with a **concrete** type that implements it. The caller sees that type, so the calls on the result are direct as well
* Default implementations allowed
* No instance state
* Static dispatch by default
* **A protocol is not the type of a field or of a stored element.** Use a type parameter, or an `abstract class` when the storing class should stay one type (`memory.md` §10.1.4)

---

### 4.1 Protocol Inheritance

```bestie
protocol Object ext Hashable, Comparable, Printable
```

**Rules:**

* All parent protocol methods are included
* Method resolution is compile-time
* Protocols **do not form runtime hierarchies**

---

### 4.2 Default Method Conflict Resolution

Conflict resolution follows the same rules as Java interfaces:

---

**Rule 1 — Class implementation always wins:**

A concrete implementation in the class takes priority over any protocol default, regardless of how many protocols are involved.

```bestie
protocol A { fun greet(): str = "A" }

class C impl A {
    fun greet(): str = "C"    // wins — class beats protocol default
}
```

---

**Rule 2 — More specific protocol wins:**

If protocol `B ext A` overrides a default from `A`, `B`'s version takes priority when a class implements `B`.

```bestie
protocol A { fun greet(): str = "A" }
protocol B ext A { fun greet(): str = "B" }   // more specific

class C impl B {
    // no override needed — B.greet wins over A.greet
}
```

---

**Rule 3 — Ambiguous conflict requires explicit resolution:**

When two independent protocols provide conflicting defaults and neither is more specific, the implementing class **must** explicitly override and resolve by calling the desired protocol's default via `Protocol.method(this)`:

```bestie
protocol A { fun greet(): str = "A" }
protocol B { fun greet(): str = "B" }

class C impl A, B {
    override fun greet(): str = A.greet(this)    // explicit — pick A's default
}
```

Without the explicit override, the compiler emits a **compile-time error**:

```
error: 'C' inherits conflicting defaults for 'greet' from protocols A and B — must override explicitly
```

---

**Rule 4 — Class hierarchy beats protocol defaults:**

A method inherited from a parent class takes priority over a protocol default, even if the protocol is implemented lower in the hierarchy.

```bestie
open class Base {
    fun greet(): str = "Base"
}

protocol A { fun greet(): str = "A" }

class Child ext Base impl A {
    // Base.greet wins — no override needed, no conflict
}
```

---

### 4.3 Implementing Protocols (No Anonymous Classes)

Bestie has **no anonymous classes** — there is no inline `impl Protocol { ... }` object expression and no on-the-fly subclass. Every implementer is a **named** type.

* **Multi-method protocols** are implemented by a named class. For locality near the use site, that class may be file-private or an inner class (section 8); it remains named, statically dispatched, and compile-time laid out.
* **Single-abstract-method (SAM) protocols** may instead receive a **lambda** directly — the compiler synthesizes the implementer at compile time. See `core/fp.md` §16.2 for the exact SAM conversion rules.

This keeps every behavior contract backed by either a named type or a lambda value, with no unnamed runtime types. The anonymous construct in Bestie is the **lambda**, not the class.

---

## 5. Casting Rules (Classes & Protocols)

Casting in Bestie is **explicit, directional, and binding-aware**.

### 5.1 Upcasting (Implicit, Safe)

Allowed when moving **from concrete to abstraction**.

```bestie
val own s: Shape = Circle.new()           // owned as a Shape
val own p: Printable = Circle.new()

val own c = Circle.new()
describe(c.address())                     // ptr<Circle> where a ptr<const Shape> is expected
```

* Always safe
* The object is the same one, at the same address. It is never copied or cut down to the base part (`memory.md` §6.7)
* Owning an object as its base needs a base with a `virtual` or `abstract` method, or a sealed one, so that freeing it finds the real type. Pointing at it as its base always works
* Compile-time verified
* Preserves early binding unless `virtual` is involved

---

### 5.2 Downcasting (Explicit, Checked)

Required when moving **from abstraction to concrete**.

```bestie
val r = (s as Circle).radius              // use it in place
val c = (s as Circle).address()           // ptr<Circle> — point at it
val own k = (move s) as Circle            // take it over; s is invalid afterwards
```

The cast gives **the same object** with another type. It does not make a second owner, so `val c = s as Circle` is a compile-time error for a `class`, as `val b = a` is (`memory.md` §6.6). When `s` is a pointer, cast the object it points at: `(s.val as Circle).address()`, which stays read-only if `s` is a `ptr<const Shape>`.

Rules:

* Must use `as`
* Fails at compile time if statically impossible
* Runtime check exists only for `virtual` and sealed hierarchies; on any other base, a downcast is a compile-time error
* Sealed hierarchies may lower the check to a compact type-tag test
* Runtime check uses compiler-emitted type metadata, not reflection APIs
* **A failed check panics**, in every build mode, and the message names both types: `cast failed: Rectangle is not a Circle` (`exceptions.md` §4.1)
* No check is emitted where the compiler can prove the type. `@trusted` removes the check, and a wrong cast is then undefined behavior

`s as Circle` therefore states a fact: this object is a `Circle`, and anything else is a bug. When it is a question, ask it with `is`, which has an answer for both cases:

```bestie
if (s is Circle as c) { … } else { … }     // may be something else
val c = (s as Circle).address()            // must be a Circle, or the program is wrong
```

This differs from `try (n as Errno)` (§3.3) and `try (x as Score)` (`lang.md` §6.2) on purpose. Those check **data**, which often comes from outside the program and can be wrong in a correct one, so they return an error.

---

### 5.3 Class ↔ Protocol Casting

```bestie
val own p: Printable = Circle.new()
val c = (p as Circle).address()
```

Rules:

* Upcast to protocol is implicit
* Downcast requires `as`, and panics if the object has another type, as in §5.2
* No reflection-based type discovery
* For a sealed protocol the possible types are known at compile time, so a cast to any other type is a compile-time error

---

### 5.4 Binding Preservation Rules

* Static calls remain statically bound after casting
* Dynamic dispatch only occurs for `virtual` methods
* Casting **never introduces late binding**

---

### 5.5 Type Checking with `is` (instanceof-equivalent)

`is` is Bestie's runtime type-test operator. It is the equivalent of Java's `instanceof`: it answers the question *"does this value's actual type conform to `T`?"* and evaluates to a `bool`.

```bestie
val matched: bool = shape is Circle
```

**Where it is meaningful:**

`is` only performs a *runtime* test where a runtime type actually exists:

* `virtual` hierarchies (`open` / `abstract class` with a `virtual` or `abstract` method) — the check reads compiler-emitted type metadata.
* Sealed hierarchies — the check lowers to a compact type-tag comparison (no metadata pointer walk).

In both cases the test uses compiler-emitted type information, **never reflection or a general RTTI API**.

An `open class` with neither has no run-time type. Testing or downcasting such an object through its base is a compile-time error (`memory.md` §6.7).

**Static (compile-time) resolution:**

For a value whose concrete type is fully known at compile time (no `virtual` involved), `x is T` is resolved at compile time to a constant `true` or `false`. Because static dispatch already knows the type, a check that can never vary is redundant — the compiler emits a warning:

```
warning: 'x is Circle' is always true — type is statically known, 'is' check is redundant
```

**Test and name in one step — `is T as name`:**

A test is almost always followed by a use of the object as the tested type. `as name` gives it a name of that type, so no separate cast is needed:

```bestie
open class Shape {
    virtual fun area(): float64
}
class Circle ext Shape { radius: float64 }
class Rectangle ext Shape { width: float64; height: float64 }

fun describe(s: ptr<const Shape>): own str {
    if (s.val is Circle as c) {
        return "circle r=${c.radius}"            // c: Circle
    }
    if (s.val is Rectangle as r) {
        return "rect ${r.width}x${r.height}"     // r: Rectangle
    }
    return "unknown shape"
}

val own shape: Shape = Circle.new(radius: 2.0)
println(describe(shape.address()))               // still ours; describe can only read it
```

`describe` only looks at the shape, so it takes a `ptr<const Shape>`. A plain `s: Shape` is a compile-time error, because a `class` cannot be copied into a parameter (`memory.md` §6.1). The test is written on the object, `s.val`, and not on the pointer.

The name exists only where the test is known to have succeeded: in the block, and in the rest of an `and` chain to the right of the test.

```bestie
if (s is Circle as c and c.radius > 10.0) { highlight(c.address()) }

if (s is Circle as c or s is Rectangle) { … }    // ❌ compile error: c may not exist in the block
if (not (s is Circle as c)) { … }                // ❌ compile error: c never exists in the block
```

* `c` is **the same object** as `s`, not a copy: a second name for it, by the rules of `memory.md` §6.6. It can be read and mutated through as far as `s` can, so it is read-only in `describe` above. It cannot be moved, freed, or stored, and `s` cannot be assigned, moved, or freed inside the block. Pass it on with `c.address()`.
* `c` cannot be reassigned, as with `val`.
* The type of `s` itself does not change. Bestie has no smart casts: the new type always comes with a name in the source.
* There is one test and no second check. The code is the same as a test followed by an unchecked cast in C.
* After `is T`, `as` is followed by a name, never a type. It gives a name, as in `import net.http.client.HttpClient as Client`. Everywhere else in an expression, `as` is a cast (§5.2).
* `is` also tests for one variant of an `enum`: `if (msg is Message.Text(val body))` (`lang.md` §24.9).
* To test several types, use `switch` with `case T as name` (`lang.md` §24.8).

**Rules:**

* `is` respects the hierarchy: `child is Base` is `true` when `child`'s runtime type derives from `Base` (matching `instanceof` semantics).
* Negation uses `not`: `not s is Circle`. `!` is not boolean negation in Bestie — it is the error-union operator and the overflow-trap suffix (`lang.md` §15.1).
* `is` against an unrelated type that can never match is a **compile-time error**, not a runtime `false` (e.g. `circle is String` where the types share no hierarchy).
* For sealed hierarchies, prefer an exhaustive `switch` (section 12.1, `lang.md` §24.8) over chains of `is`; the compiler can then verify all cases are handled.
* `is` introduces no late binding and no reflection — it is purely a type-tag / metadata comparison resolved by the compiler.

---

## 6. Inheritance & Override Rules

* `override` mandatory on every overriding method
* Signature must match exactly
* A `virtual` or `abstract` method cannot be generic or take a protocol-typed parameter (§6.1)
* Only `open` and `abstract` classes are inheritable
* A closed `class` cannot be extended
* A closed `class` may extend an `open` or `abstract` base

Overriding is distinct from lexical shadowing: it replaces a `virtual` method's implementation and is resolved by dynamic dispatch, whereas shadowing only hides a binding in a nested scope at compile time. Bestie has **no member hiding** — a subclass may not redeclare an inherited field or non-`virtual` method. See `core/lang.md` §4.8.4 for the shadowing-vs-overriding distinction.

### 6.1 Overridable Methods Are Not Generic

A `virtual` or `abstract` method has **no type or value parameters of its own**, and none of its parameters has a **protocol type**. A protocol-typed parameter such as `out: ptr<Writer>` is a type parameter written in a shorter way, because the method is compiled for each type it is called with (`memory.md` §10.1.4).

```bestie
abstract class Report {
    abstract fun writeTo(out: ptr<Writer>): void ! WriteError        // ❌ compile-time error
    abstract fun <T impl Printable> add(item: ptr<const T>): void    // ❌ compile-time error
}
```

```
error: 'writeTo' is abstract, so its parameter 'out' cannot have the protocol type 'Writer'
       every override would be compiled for every Writer in the program
       use an abstract class or a 'fn[]' as the parameter, or a type parameter on 'Report'
```

**Why.** A call to such a method picks the override at run time. Every override would therefore have to exist for every type that any call passes: ten reports and ten writers make a hundred functions, and nothing in the source shows it.

**What to write instead:**

| Need | Form |
| ---- | ---- |
| The method uses one operation of the argument | A callable view: `abstract fun writeTo(emit: fn[](slice<byte>) -> void ! WriteError): void ! WriteError` (`fp.md` §6.4) |
| The method uses several operations | An abstract class as the parameter type |
| One object always works with the same type | A type parameter on the class: `abstract class Report<W impl Writer>` |

```bestie
abstract class Report {
    abstract fun writeTo(emit: fn[](slice<byte>) -> void ! WriteError): void ! WriteError
}

try report.writeTo([out = file.address()](bytes) => out.val.writeAll(bytes))
```

* The rule covers every method that can be overridden, and every `override` of one. The type parameters of the **class** may be used freely: `abstract class Repository<T> { abstract fun find(id: int): own T ? }`.
* Other methods are not affected. A plain method of an `open` or `abstract` class may be generic, and may call the overridable ones.
* The methods of a protocol may be generic and may take protocol-typed parameters, because calls to them are resolved at compile time. A class method that implements such a method cannot be `virtual`. `override` on a protocol's default method (§4.2) does not make the method overridable.

---

### 6.2 Default Implementation Resolution

Priority order (highest to lowest):

1. Concrete implementation in the class itself
2. Method inherited from the parent class
3. More specific protocol default (protocol that extends another)
4. Protocol default implementation

When two protocol defaults are equally specific and conflict, explicit resolution is required — see section 4.2 Rule 3.

Protocol defaults are **never implicitly chained**.

---

Inheritance in Bestie is explicit:

* `ext` extends exactly one class
* `impl` implements one or more protocols

---

## 7. Visibility Modifiers

| Modifier | Scope                                             |
| -------- | ------------------------------------------------- |
| `public`    | Visible outside the module (exported API)         |
| `internal`    | Visible anywhere within the same module (default) |
| `protected` | Visible to subclasses only                        |
| `private`   | Visible inside the declaring type — or, at top level, inside the declaring **file** |

**Rules:**

* `internal` is the default — no modifier means `internal`
* `protected` applies only within inheritance hierarchies
* Inner declarations cannot widen visibility beyond their enclosing declaration
* A modifier is written on **each declaration** it applies to. There are no visibility sections or blocks (`private:` / `private { … }`)

**Why `internal` is the default — for types and members alike.**

The boundary that encapsulation protects is the **module**, and that boundary is already opt-in: nothing leaves a module unless it is declared `public` *and* listed in the module's `exports` (`modules-and-packaging.md` §7). A module's code is owned by one team and compiled together, so hiding a member from the rest of the module protects little and costs a lot.

* **Data stays readable.** `data class Point { x: int; y: int }` is used as `p.x` everywhere in its module. Private-by-default members would force `public` on every field, or a property per field — the getter boilerplate of Java and C#.
* **Mutation is already controlled by `val`.** A `val` field cannot be written after construction, by anyone (`immutability.md`). The remaining case — a `var` readable across the module but written only by its own type — is `private set` (§10.1).
* **Narrowing is one word where it matters.** `private` marks the real internals of a type; `public` marks the exported API. Code in between writes nothing.

This is Swift's choice, for the same reason. Kotlin's `public` default exposes too much across libraries; C#'s `private` members and Rust's private-everything make the common case the verbose one.

**`private` at top level is file-private.**

`private` always means "the smallest enclosing declaration." Inside a type that is the type; at top level there is no enclosing type, so the smallest enclosing declaration is the **file**:

```bestie
private class JsonWriter impl Serializer {   // usable only in this file
    fun write(v: Value): own str { ... }
}

public fun encode(v: Value): own str {
    return JsonWriter.new().write(v)          // fine — same file
}
```

This is the mechanism behind the "file-private helper" idiom used in section 4.3 and `core/fp.md` §16.1: a multi-method protocol is implemented by a named class that never becomes part of the module's surface.

The file is already a meaningful scope in Bestie — `sealed` declarations are file-scoped (section 12), and a sealed hierarchy's permitted types must all live in one file. Top-level `private` uses the same boundary.

Rules:

* A top-level `private` declaration is visible only within its `.bst` file, regardless of package or module
* It can never be exported (`modules-and-packaging.md` §7.2)
* It does not participate in a module's `exports` list, and listing it is a compile-time error
* Two files in the same module may each declare a `private` symbol of the same name without collision

---

## 8. Inner Classes

Inner classes are **lexically nested**, not implicitly bound.

Rules:

* No implicit capture of outer instance
* No hidden references
* Explicit qualification required
* Visibility constrained by outer declaration

For construction rules specific to inner classes — including how the outer `init()` owns and sequences inner construction, and how fallible inner init propagates — see section 11.9.

---

## 9. `this` and `super` Resolution

### 9.1 `this`

* Always resolves statically
* Refers to lexically enclosing instance
* No implicit rebinding

---

### 9.1.1 Consuming Methods (`own this`)

A method may **consume** its receiver by declaring the receiver `own this`. Calling it discharges the instance's ownership obligation, and the binding is invalid afterwards — exactly as if it had been passed to a `fun f(own x: T)` (`memory.md` §6.2). It needs the owner: it cannot be called through a `ptr<T>`.

```bestie
class Transaction {
    fun commit(own this): void ! DbError
    fun rollback(own this): void ! DbError
}
```

```bestie
val own tx = try conn.begin()
try tx.commit()
tx.rollback()      // ❌ 'tx' was consumed by 'commit'
```

**Rules:**

* Only a reference class kind (`class`, `open class`, `abstract class`) may declare a consuming method — value kinds are copied at the call, so there is nothing to consume.
* A protocol may require one: `protocol Transaction { fun commit(own this): void ! E }`. Only a reference class kind can then implement the protocol.
* A consuming method is the **only** method form that discharges an ownership obligation other than `free()` / `freeDeep()`. It is responsible for releasing the instance's storage before returning.
* `this` inside the body is an owned value: it may be moved, stored, or freed, but it must be discharged exactly once on every path.
* A consuming method may not be `virtual`. Dynamic dispatch would make the discharge depend on the runtime type, and the compiler must know statically that the obligation was met.
* `defer` and `errdefer` may call one, and it then counts as the discharge of the object, as `free()` does (`lang.md` §23.4). `defer t.join()` waits for a thread on every path. For a transaction, `errdefer tx.rollback() catch |e| { }` rolls back when a later step fails, and `commit` ends it otherwise. A plain `defer tx.rollback()` together with `tx.commit()` is a double-free error.

**Why this exists.** It lets a type express *"this object must be finished, and there is more than one way to finish it"* — which ordinary `free()` cannot say. A transaction that is neither committed nor rolled back is the canonical case: with consuming methods, forgetting both is the ordinary leak error from `memory.md` §7.4, reported at compile time rather than surfacing as a held lock in production. `bestie.api.db` §8.1 is the worked example.

**Two kinds of finishing.** The class decides whether `freeDeep()` may finish it too, by the visibility of its `deinit` (§11.11):

| The object | Declares | Then |
| ---------- | -------- | ---- |
| Holds a resource that can simply be let go: a file, a socket | `deinit()`, which lets it go, and `close(own this)` | `f.close()` is what you write. `freeDeep()` on an object that contains a `File` closes it as well |
| Must be finished by a decision: a transaction, a request that needs an answer | `private deinit()` | `free()` and `freeDeep()` on it are compile-time errors, and so is `freeDeep()` on an object that contains one. Only its consuming methods end it |

---

### 9.2 `super`

* Compile-time resolvable only
* Refers to immediate parent
* Forbidden in inner classes and protocols
* `super.init(...)` must appear exactly once in any derived class `init()`, preceded only by a `this`-free prologue — see section 11.3

---

## 10. Properties (Fields with Accessors)

**Most classes need only fields.** `var port: int` is read and written directly, `val port: int` is read-only, and `var count: int => { private set }` can be written only by its own class (§10.1). None of them needs a getter or a setter, and adding logic later does not change the callers, because a property is used exactly like a field.

A **property** is for a value that is computed when it is read, or checked when it is written. It looks like a field at the call site and compiles to methods:

* A `val` property has a `get` body.
* A `var` property has a `get` body and a `set` body.

**There is no hidden storage.** A property has no field of its own, so each accessor has a body that says where the value comes from. A property either is **computed** from other fields, or **guards** a private field that the class declares. An accessor without a body, such as `=> { get; set }`, is a compile-time error: it would name a value that is kept nowhere. Write a plain field. (`=> { private set }` is not an accessor. It limits who may write a field, §10.1.)

```bestie
class Temperature {
    private var _celsius: float64

    // read-only computed property — a `get` body derives the value, no stored field of its own
    val fahrenheit: float64 => {
        get { return this._celsius * 9.0 / 5.0 + 32.0 }
    }

    // read/write property — `get` and `set` bodies wrap an explicit field
    var celsius: float64 => {
        get { return this._celsius }
        set(value) {
            if (value < -273.15) { panic("temperature below absolute zero") }
            this._celsius = value
        }
    }
}
```

**Accessor body rules:**

* The `get` body must `return` a value of the property's declared type.
* The `set` body receives the incoming value as a parameter — `set(value) { ... }`. The parameter name is chosen by the author (`set(v)` is equally valid).
* A `val` property may declare a `get` body only. A `var` property may declare both a `get` and a `set` body.
* An accessor body follows normal method rules (ownership, visibility, static dispatch). Accessors are **not** `virtual`.
* A `get` returns a copyable value, a view, or a `ptr<T>`. To show an object that the class owns, return its address: `val home: ptr<const Address> => { get { return this._home.address() } }`. New text or a new object comes from a method, not a property, because the caller has to free it.
* A `get` cannot fail with an error, and neither can a `set`. An assignment that can be refused for a reason the caller should handle is a method: `try server.setPort(n)`.

**Allowed contexts:**

* Allowed in classes
* Allowed in inner classes
* Forbidden in protocols
* Discouraged in `data`/`value` classes (prefer direct fields)

### 10.1 Narrowing Write Access — `private set`

A `var` field may be readable at its declared visibility but writable only inside its own type:

```bestie
class Counter {
    var count: int => { private set }     // read anywhere in the module; written only by Counter

    fun bump() { this.count += 1 }        // ✅ inside Counter
}

val own c = Counter.new(count: 0)
c.bump()
log(c.count)                              // ✅ read
c.count = 10                              // ❌ compile-time error — count's setter is private
```

Rules:

* `=> { private set }` on a `var` with no accessor bodies is a **stored field**, not a property. Reads and writes are plain field accesses — no methods are generated. The only effect is that an assignment outside the allowed scope is a compile-time error.
* The modifier may be `private` or `protected` (`protected set` lets subclasses write). It may only **narrow** the field's visibility, never widen it.
* Only `set` takes a modifier. Reading is always at the declared visibility; a field that should be hidden entirely is `private var`.
* A bodied property may narrow its setter the same way: `private set(value) { ... }`.
* Construction is inside the type, so the generated memberwise `init` (§11.4) and `Type.new(count: 0)` still set the field.
* Reflection follows the same rule: code outside the type sees the field but cannot write it (`metaprogramming.md` §2.1).
* Not allowed on `val` fields, which have no setter at all.

---

## 11. Construction & Destruction Rules (`init` / `deinit`)

### 11.1 Construction Call Site — `Type.new(...)`

A value is constructed at a call site with **`Type.new(...)`**, or with the name of a constructor that has one, such as `Regex.compile(...)` (§11.12). Arguments, if any, go on the call. There is no separate `Type(...)` expression and no `Type.init(...)` at the call site.

```bestie
User.new()
User.new(id: 1, name: "alice")
Connection.new("localhost", 9000)
```

Internally the language still has two phases; the call site writes one verb:

1. **`init(...)` — declaration and internal delegation.** Written only inside the type: the `init(...)` overloads, `super.init(...)`, and `this.init(...)` (§11.3, §11.5). The word `init` is never part of the external call.
2. **`.new(...)` — materialization.** Selects the matching `init(...)` overload, allocates storage (heap for reference classes, yielding an `own Type`; stack/inline for `value` and `data` classes), then runs the prologue, the `super.init(...)` chain, and field initialization (§11.2). A named constructor does exactly the same with the `init` of that name.

The two phases are **one atomic construction**. A partially-constructed object is never observable. The caller receives a fully-initialized object or an error (§11.6).

`new` without arguments is valid when the selected `init` has no required parameters (`User.new()`). `new` with arguments is the usual form (`User.new(id: 1)`).

**Rejected at the call site:**

```bestie
User()                         // ❌ not a constructor
User(id: 1).new()              // ❌ Type(args) is not an expression
User.init(id: 1)               // ❌ init is not callable from outside
User.init(id: 1).new()         // ❌ verbose form, not in the language
User.new().init(id: 1)         // ❌ would expose an uninitialized object
```

`free()` and `freeDeep()` still take **no arguments**. Arguments belong only to construction.

Construction may be restricted with visibility on `init` (§11.8). `.new` is the default everywhere: `thread`, `Fiber`, and every collection are constructed with it. A type uses a name only for the reasons in §11.12.

---

### 11.2 Field Initialization Order

Fields are initialized in **declaration order**, top to bottom, as they appear in the class body.

```bestie
class Connection {
    own host: str    // initialized first
    port: int        // initialized second
    socket: Socket   // initialized third
}
```

Rules:

* Each field must be assigned exactly once inside `init()` before any use
* A field may not be read before it is assigned in the same `init()` body
* The compiler enforces full initialization of all fields before `init()` returns
* Fields with default values (e.g., `port: int = 80`) are treated as if the assignment appears at the top of `init()` before any user code, in declaration order

---

### 11.3 Base-Class Initialization Order and the Constructor Prologue

In a derived class, every `init()` must call `super.init(...)` **exactly once** on every path. It need not be the literal first statement: it may be preceded by a **prologue** — a run of statements that does not touch the instance under construction.

```bestie
open class Shape {
    own color: str

    init(own color: str) {
        this.color = move color
    }
}

class Circle ext Shape {
    radius: int

    init(color: str, radius: int): ! ShapeError {
        if (radius <= 0) { return ShapeError.BadRadius }   // prologue: validate before building the base
        super.init(color.toStr())              // our own copy of the text; ends the prologue; base now initialized
        this.radius = radius                   // derived fields follow
    }
}
```

**Prologue rules:**

* A prologue statement may read the `init()` parameters and locals, compute values, and return an error from a fallible `init()` (`exceptions.md` §2.5).
* A prologue statement may **not** read or write any field of `this`, call any method on `this` or `super`, take `this.address()`, or otherwise observe the instance being constructed. Violations are a compile-time error.
* `super.init(...)` — or a delegating `this.init(...)` (§11.5) — **ends the prologue**. Exactly one such call must be reached on every path through the `init()` body.
* After `super.init(...)` returns, all base fields are fully initialized, `this` becomes accessible, and derived-field assignment proceeds in declaration order (§11.2).

**Rules:**

* No access to `this` fields or methods before `super.init(...)` — only the `this`-free prologue may precede it
* The compiler rejects any derived-class `init()` that does not reach `super.init(...)` (or a delegating `this.init(...)`) exactly once on every path
* All base fields are fully initialized before any derived field assignment begins
* This applies transitively — if the base itself derives from another class, its own `init()` follows the same prologue-then-`super.init(...)` shape
* Since Bestie supports single inheritance only (`ext` binds exactly one class), initialization order is always a linear chain with no diamond ambiguity
* Because the prologue cannot touch `this`, a failure returned from the prologue needs **no field drops** — nothing has been initialized yet. This is strictly cheaper than failing after `super.init(...)`, which must drop the base (§11.6).

> **Why narrower than Java's flexible constructor bodies (JEP 482):** Java's main motivation is initializing subclass fields *before* `super()` so base-class virtual calls don't observe uninitialized derived state. Bestie forbids `virtual` calls in `init()` entirely (§11.7), so that motivation does not apply — the prologue exists purely for early validation/argument computation and pairs with fallible construction (§11.6). Writing `this` fields before `super.init(...)` remains forbidden, preserving the linear "base fully initialized before any derived field" invariant.

---

### 11.4 Compiler-Generated Memberwise Initializer

If no `init()` is declared, the compiler generates a **memberwise initializer**: one parameter per field, in declaration order, with each parameter name matching the field name.

```bestie
data class Point {
    x: int
    y: int
}
// compiler generates: init(x: int, y: int)
// called as: Point.new(x: 3, y: 4)
```

Rules:

* The compiler-generated init is **removed entirely** once any explicit `init` is declared, with or without a name. No implicit default-argument constructor is retained.
* For a derived class with no explicit `init()`, the compiler generates a memberwise init that calls `super.init(...)` for the base fields first, then initializes derived fields, in declaration order.
* `data class` and `value class` always receive a compiler-generated memberwise init unless an explicit `init` is declared.
* If a field has no default value and no `init()` is declared, the field **must** appear as a parameter in the generated init — there is no zero-initialization of arbitrary types.

**No header constructor.** Bestie has no primary-constructor syntax — a class never declares parameters on its own declaration line:

```bestie
class UserService(val db: Database, val logger: Logger)   // ❌ not Bestie

class UserService {                                        // ✅
    val ref db: Database
    val ref logger: Logger
}
// generated: init(db: ptr<Database>, logger: ptr<Logger>)
// called as: UserService.new(db: theDb.address(), logger: theLogger.address())
```

The qualifier of a field decides how its generated parameter is passed, so the call shows what happens to each object (`memory.md` §6):

| Field | Generated parameter | Call |
| ----- | ------------------- | ---- |
| `x: int` — a value | `x: int` | `x: 3` |
| `own leader: Employee` | `own leader: Employee` | `leader: move ann`, or a new object |
| `ref db: Database` | `db: ptr<Database>` | `db: theDb.address()` |

The generated memberwise initializer already provides everything a header constructor would, from a declaration that also states each field's ownership qualifier (`memory.md` §10.1.1) — which a parameter list has no natural place for. Adding a second spelling for the same construction would mean two places to look for a field list, and Bestie keeps one spelling per idea.

---

### 11.5 Multiple `init()` Overloads

A class may declare multiple `init()` overloads, distinguished by their parameters. A call chooses one by the rules of §2.1.

```bestie
class Server {
    own host: str
    port: int

    init(own host: str, port: int) {
        this.host = move host
        this.port = port
    }

    init(own host: str) {
        this.init(move host, port: 80)    // delegating constructor
    }
}
```

Rules:

* An `init()` may delegate to another `init()` overload of the same class using `this.init(...)`. Like `super.init(...)`, it ends the prologue (§11.3) and may be preceded only by `this`-free statements
* `this.init(...)` and `super.init(...)` are mutually exclusive — exactly one applies per `init()` body, and it ends the prologue
* Delegation chains must terminate; circular delegation is a compile-time error
* All paths through every `init()` overload must fully initialize all fields before returning

---

### 11.6 Fallible Construction

`init()` may declare a recoverable failure via the `!` return type.

```bestie
errors ConnectionError { InvalidHost, PortOutOfRange }

class Connection {
    own host: str
    port: int

    init(host: str, port: int): ! ConnectionError {
        if (port > 65535) { return ConnectionError.PortOutOfRange }
        this.host = host.toStr()        // copy the text only once the input is valid
        this.port = port
    }
}

val own conn = Connection.new("localhost", 9000) catch |err| { ... }
```

Rules:

* Fallible `init()` propagates using the standard `!` error-return mechanism
* On error return, the compiler inserts field-drop logic for any fields already initialized, in **reverse initialization order**
* Base-class fields (initialized via `super.init()`) are dropped after all derived fields are dropped — the reverse of the initialization chain
* The partially-constructed object is freed before the error is returned to the caller; the caller never holds a partially-initialized instance
* Panic during `init()` is unrecoverable; the program terminates immediately. Partially-initialized fields are not dropped. This is consistent with the language-wide guarantee that panics do not unwind.

---

### 11.7 Virtual Methods Forbidden During Construction

Calling `virtual` methods from within any `init()` body is a **compile-time error**.

```bestie
open class Base {
    virtual fun configure() { ... }

    init() {
        this.configure()    // error: virtual call forbidden in init()
    }
}
```

Reason: during `init()`, the derived class is not yet fully initialized. Dispatching to an overridden method in the derived class would access uninitialized derived fields.

Rules:

* Any call to a `virtual` method within an `init()` body — on `this`, on `super`, or on a field value — is rejected at compile time
* Calls to non-virtual methods and protocol methods with static dispatch are permitted
* This restriction applies to all `init()` overloads, including delegating constructors

---

### 11.8 Restricting Construction

Construction is restricted with **visibility on `init`**, not with annotations. There is no `@noNew`, `@noInit`, or `@noConstruct`.

| Goal | Spelling |
| ---- | -------- |
| No `Type.new(...)` outside the module; it still works inside | `init` with default (`internal`) visibility |
| No `Type.new(...)` outside the declaring type | `private init` |
| Construction only through a named constructor | `private init`, and a `public init name(...)` (§11.12) |
| No user-visible construction path at all | every `init` is `private` |

```bestie
class DbHandle {
    private init(conn: RawConn) { ... }

    init(dsn: str): ! DbError {          // internal — the intended entry point
        this.init(openRaw(dsn))
    }
}
```

Two existing rules do all the work:

* An `init` declared without `public` is `internal` (§7), so `DbHandle.new(conn)` is already unavailable to another module.
* Declaring **any** `init` removes the compiler-generated memberwise initializer (§11.4), so there is nothing to suppress separately.

An opaque handle materialized entirely by FFI declares a `private init` with no body reachable from Bestie; the foreign layer produces the value (`api/foreign.md`).

---

### 11.9 Inner Class Construction

Inner classes have no implicit reference to the outer instance (see section 8). Their construction follows the same rules as any top-level class.

```bestie
class Outer {
    class Inner {
        size: int
        init(size: int) { this.size = size }
    }

    inner: Inner

    init() {
        this.inner = Inner.new(size: 42)   // outer explicitly constructs inner
    }
}
```

Rules:

* The outer class's `init()` is responsible for constructing any inner class instances it owns, as part of its normal field initialization order
* An inner class's `init()` cannot implicitly reference the outer instance — any access must be passed explicitly as a parameter
* Inner class construction failure (fallible `init()`) propagates to the enclosing `init()` via the standard `!` mechanism and triggers field drops as per section 11.6
* `value class` inner classes are copy-initialized; their fields are laid out inline in the outer object's memory

---

### 11.10 No Implicit Zero Initialization

Bestie **never zero-initializes fields implicitly**. Every field must receive a value either from a default expression in the class body or from every code path through every `init()`. Forgetting to initialize any field is a **compile-time error**.

```bestie
class Counter {
    count: int          // ❌ no default, no init() — compile-time error
}

class Counter {
    count: int = 0      // ✅ explicit default in class body
}
```

This rule applies to all class kinds: `class`, `open class`, `abstract class`, `data class`, and `value class`.

There is no "zero state" implicitly assigned to any type. Absence of a value is not the same as zero — if a field genuinely may not hold a value, declare it as `T ?`:

```bestie
class Session {
    userId: int
    own token: str ?             // explicitly absent until authenticated

    init(userId: int) {
        this.userId = userId
        this.token = absent
    }

    fun authenticate(own tok: str) {
        if (val own old = move this.token) { old.free() }
        this.token = move tok    // a T is accepted where T ? is expected
    }
}
```

Using `T ?` for lazy or conditional fields makes the absent state a first-class part of the type. The caller must handle both present and absent — no accidental null dereference, no silent missing-value bug.

---

### 11.11 Destruction (`deinit`)

Bestie has **no C++-style destructor and no RAII**. `deinit()` is never invoked implicitly and never runs at scope exit. It is an explicit, deterministic cleanup hook that runs **only** because the programmer calls `free()` or `freeDeep()`. See `core/memory.md` §7 for how the call site drives it and why this does not reintroduce implicit cleanup.

A class may declare at most one `deinit()`, for teardown that field drops alone cannot express — closing a socket, releasing an FFI handle, or `c.free()`-ing a `ptr<T>` field (see `memory.md` §10.1.1):

```bestie
class Connection {
    socket: ptr<RawSocket>

    init(host: str): ! ConnectionError {
        this.socket = os.openSocket(host) catch |e| { return ConnectionError.Unreachable }
    }

    deinit() {
        os.closeSocket(this.socket)    // teardown co-located with the type
    }
}

val own c = Connection.new("localhost") catch |e| { ... }
c.free()    // runs c.deinit(), then releases c's storage
```

**Rules:**

* **`private deinit()` keeps `free()` and `freeDeep()` for the class itself.** Outside it both are a compile-time error, and the object ends only through a consuming method (§9.1.1), as a `thread` ends with `join` or `detach`. The body may be empty.
* `deinit()` takes no parameters and declares no return type. It **cannot** be fallible (no `! ErrorSet`); an unrecoverable cleanup problem must `panic`.
* `deinit()` runs when `free()` or `freeDeep()` is explicitly called on a live, fully-constructed instance. It is **not** called at scope exit, and the compiler still requires explicit discharge of every ownership obligation (`memory.md` §7.4).
* **Execution order** — `x.freeDeep()`: (1) run `x.deinit()`; (2) drop `own` fields in **reverse** declaration order; (3) release `x`'s own storage. `x.free()`: run `x.deinit()`, then release only `x`'s storage — its direct `own` fields must already have been discharged (`memory.md` §7.1).
* **Hierarchy chaining** — for an `open`/`abstract class` hierarchy, `deinit()` chains **most-derived first**, then each base `deinit()` up the chain, reversing the `super.init(...)` order. The compiler inserts the base calls automatically; do **not** call `super.deinit()` manually.
* `deinit()` may read fields and call non-`virtual` methods. Calling a `virtual` method from `deinit()` is a compile-time error, for the same reason as §11.7: while a base subobject is being destroyed, the derived part may already be torn down.
* `deinit()` must not move `this`, transfer ownership of `this`, or create a new owning alias of the instance — **resurrection is forbidden**.
* `deinit()` is **not** invoked on construction failure. If a fallible `init()` returns an error, only the already-initialized fields are dropped in reverse order (§11.6); a never-completed object has no `deinit()`. `deinit()` pairs only with a *completed* `init()`.
* A `panic` inside `deinit()` terminates the program immediately, consistent with the language-wide no-unwind guarantee. Fields not yet dropped are not cleaned up.
* Only reference class kinds may declare `deinit()`: `class`, `open class`, `abstract class`. `value class`, `data class`, and `enum` cannot — they hold no `own`/`ref` fields (`memory.md` §10.1.1) and thus own no resource requiring teardown. An `enum` with an `own` payload still has its owned field freed by `freeDeep()`, but hosts no `deinit()` body.

---

### 11.12 Named Constructors — `init name(...)`

An `init` may have a name. The call site then uses that name in place of `new`:

```bestie
class Regex {
    public init compile(pattern: str): ! RegexError { ... }
}

value class Color {
    r: uint8
    g: uint8
    b: uint8

    init(r: uint8, g: uint8, b: uint8) {
        this.r = r
        this.g = g
        this.b = b
    }

    init gray(level: uint8) {
        this.init(r: level, g: level, b: level)
    }

    init parse(text: str): ! ParseError { ... }       // "#ff8800"
}

val own re = try Regex.compile(pattern)
val c1 = Color.new(r: 255, g: 136, b: 0)
val c2 = Color.gray(128)
val c3 = try Color.parse("#ff8800")
```

**It is a constructor, not a function.** The body fills in `this`; it does not return an object. So a reader of `Type.name(...)` always knows what comes back: a **new** `Type`, owned by the caller when `Type` is a `class`. It is never a shared or cached object, never a subclass, and never some other type. A Java static factory promises none of this.

**When to use a name.** `new` is the default. Add a name only when `new` would not tell the reader what happens:

| Situation | Write |
| --------- | ----- |
| The arguments are the parts of the object | `Point.new(x: 3, y: 4)` |
| The argument's type already explains itself | `Pcg32.new(seed)`, `BigInt.new(1_000)` |
| The number has a unit that should stay with it | A newtype: `Duration.new(30 as Seconds)` (`lang.md` §6.1) |
| The argument is text or bytes in some format | `Color.parse(text)`, `Regex.compile(pattern)` |
| Two constructors take the same types and mean different things | `Matrix<float64>.zeros(3, 3)`, `DateTimeFormatter.ofPattern(p)` |

A constructor that reads the type's usual text form is called `parse`.

**Rules:**

* A named `init` follows every rule of a plain one: field order (§11.2), the prologue and `super.init(...)` (§11.3), failure with `!` (§11.6), no virtual calls (§11.7), and visibility (§11.8). It is `internal` unless declared otherwise.
* The name is `camelCase`. It cannot be `new`, and a type cannot use one name for both a constructor and a method, field, or variation. Constructors of the same name may be overloaded, like plain ones (§11.5).
* **Only a plain `init` can be delegated to.** `this.init(...)` and `super.init(...)` always mean the ones without a name. An `open class` that has only named constructors therefore cannot be extended; give it a plain `init`, `protected` if only subclasses should use it.
* **Constructors are not inherited**, with or without a name. `Circle` does not get `Shape`'s.
* Declaring one removes the generated memberwise `init`, as any `init` does (§11.4). A type that validates in `parse` does not keep an unchecked `new` by accident. To have both, write both.
* It is declared inside the type: a `class`, `open class`, `immutable class`, `value class`, or `data class`. An `abstract class` cannot be constructed, so it has none. An extension cannot add one, because it could not see the private fields; outside the type, write an ordinary function.
* An `@pure` constructor works in a `const` initializer (`lang.md` §4.1).

**In generic code.** A protocol may require a named constructor. Generic code can then create a `T` without having one first:

```bestie
protocol Zero {
    init zero()
}

value class Money impl Zero, Addable<Money> {
    var cents: int64

    init(cents: int64) { this.cents = cents }
    init zero() { this.cents = 0 }

    fun add(other: Money): Money = Money.new(cents: this.cents + other.cents)
    fun addAssign(other: Money) { this.cents += other.cents }
}

fun <T impl Zero, Addable<T>> sum(xs: slice<T>): T {
    var total = T.zero()              // correct for an empty slice too
    for (x in xs) { total += x }
    return total
}
```

* `T.zero()` is resolved when `sum` is compiled for a concrete type. It is a direct call, never a virtual one.
* It gives a `T`, or an `own T` when `T` is a `class`.
* The protocol declares the signature only. There is no default body, because a protocol has no fields to fill in.
* A plain `init` cannot be required: its parameters are the parts of one particular type.
* Because constructors are not inherited, a subclass of a class that implements such a protocol must declare its own. Leaving it out is a compile-time error at the subclass. An `abstract class` passes the duty on to its concrete subclasses.

---

## 12. Sealed Declarations (File-Scoped)

Sealing defines **closed, finite sets** of declarations.

Applies to:

* Classes
* Protocols

No reflection or registration overhead.
Sealing may improve dispatch and layout because the full implementor set is known at compile time.

### 12.1 Sealed Classes

A sealed declaration explicitly enumerates which classes may `ext` a base class.

```bestie
sealed Shape permits Circle, Rectangle, Triangle

open class Shape
class Circle ext Shape
class Rectangle ext Shape
class Triangle ext Shape
```

Properties:

* Only listed classes may `ext` the sealed base
* All permitted classes must be in the same file
* Enables exhaustive match checking: a `switch` with one `case` for each type needs no `_` (`lang.md` §24.8)
* No runtime registration or reflection

Rules:
* Base must be open or abstract
* No implicit inheritance outside the permit list
* Sealing gives the hierarchy a compact type tag instead of the 32-bit type word (`memory-layout.md` §8)
* Calls through sealed hierarchies may lower to direct tag-switch dispatch instead of vtables

### 12.2 Sealed Protocols

Protocols may also be sealed with an explicit `impl` list.

```bestie
sealed protocol Token permits NumberToken, StringToken

class NumberToken impl Token
class StringToken impl Token
```

Properties:

* Only permitted types may `impl` the protocol
* All implementors are known at compile time
* Enables exhaustive protocol-based matching, with the same `case T as name` form

Rules:

* Protocol rules still apply (no state, no fields)
* Default implementations remain static

## 13. Type-Level Members

A member that belongs to the **type** rather than to an instance is either a constant or a constructor. Neither needs a `static` keyword.

### 13.1 Type-level constants — a `const` in the type body

`lang.md` §4.1 already places a `const` declared in a class or protocol body in the **type's namespace**. That is all a type-level constant is:

```bestie
class Connection {
    val own host: str

    const DEFAULT_PORT: int = 5432
}

val port = Connection.DEFAULT_PORT
```

It follows `lang.md` §4.1 exactly: compile-time evaluated, inlined as an immediate, zero bytes of data unless its address is taken. There is no per-type object, no class metadata, and **no initialization order problem** — nothing runs at startup, because there is nothing to run.

The numeric limits (`int32.MAX`, `float64.EPSILON`) are compiler-known constants of the same shape, not user declarations — see `constants.md` §3.

### 13.2 Type-level functions — there are none; use a constructor

Bestie has **no `static fun`**, and no `static` keyword at any layer.

What other languages write as a static factory is a **constructor** in Bestie: `Type.new(...)`, or a named one (§11.12).

```bestie
List<int>.new()                 // empty list
List<int>.linked.new()          // empty linked list
Set<int>.new(1, 2, 3)           // varargs init — fp.md §9
thread.new(body)                // no special-cased construction path
Channel<int>.new(16)
Connection.new(host)            // fallible init — §11.6
BigInt.parse(text)              // named init — §11.12
```

So `Type.name(...)` has one meaning for a class: it constructs a `Type`. The core types follow the same shape with built-in constructors, such as `array<int>[8].fill(0)` (`types.md` §5) and `ptr<T>.fromAddr(u)`, which gives a `ptr<T> ?` because the address may be zero (`memory.md` §8.7). The one other use of a type before the dot is `A.greet(this)`, which picks a protocol's default method and is given an instance (§4.2).

**Constructors that differ only in a unit** use a newtype (`lang.md` §6.1) rather than a name. Overload resolution then works normally, and the unit travels with the value:

```bestie
type Seconds as int64
type Millis  as int64

Duration.new(30 as Seconds)
Duration.new(30 as Millis)
```

**A function that needs no instance and constructs nothing is a top-level `fun`.** Bestie has no rule forcing functions into a type's namespace, so pausing the current fiber is `sleep(d)`, not `Fiber.sleep(d)`, and reading the clock is `now()`, not `Instant.now()`. The package already says where the function comes from.

**Restricting construction** is a visibility question, not a keyword question. An `init` declared without `public` is `internal` (§7), so `Type.new(...)` is already unavailable outside the module; `private init` narrows it to the declaring type, leaving its other constructors, named or not, as the only way in.

**What this is not.** There is no companion object, no namespace for free functions, no per-type storage, and no singleton mechanism. Bestie has no language-level singleton (section 15) and no mutable global state created by a keyword — a process-wide mutable value needs `threadlocal` (`concurrency.md` §7) or an explicit atomic / lock from `bestie.lib.concurrency`.


## 14. Thread Safety Guarantees

Thread safety comes from the **type**, not the binding. `val` makes a binding immutable — it does not make the value deeply immutable or safe to share across threads.

Always thread-safe — deep immutability is declared explicitly:

* `data class` — value semantics, no identity
* `value class` — value semantics, no identity
* `enum` — closed, no mutable state
* `immutable class` — deep immutability enforced by the compiler
* Primitive types (`int`, `float64`, `bool`, `char`, etc.)
* Immutable collections — the `immutable` variation: `List<T>.immutable`, `Set<T>.immutable`
* `const` values — stored in read-only memory

**Not** automatically thread-safe:

* `val xs: List<int>` — the binding is immutable, but the list is mutable
* A class with all `val` fields, if any field holds a mutable collection or a mutable class
* `open class` and regular `class` instances unless declared `immutable`

Note that this list has no per-binding entry. A frozen *binding* would leave every other reference to the same object free to mutate it, so it could never make sharing safe; immutability that carries a thread-safety guarantee is always a property of the type (`immutability.md` §6).

The bridge from a mutable value to a shareable one is **`freeze()`**, which consumes ownership:

```bestie
val own ls = List<int>.new()
ls.add(1)

val own frozen = ls.freeze()        // List<int>.immutable — ls is now invalid
```

Because `freeze()` is a consuming method (§9.1.1), `ls` is gone, and no mutable path to that storage survives the call. That is what makes the result safe to hand to another thread with no lock.

User responsibility:

* `open class` and mutable classes — use locks or ownership transfer
* Mutable collections — transfer ownership, or guard with a `Lock` from `bestie.lib.concurrency`
* Process-wide shared state — use atomics or locks from `bestie.lib.concurrency`

---

## 15. What Bestie Deliberately Avoids

* Implicit virtual methods
* Multiple inheritance
* General-purpose runtime RTTI APIs
* Reflection-based dispatch
* Fragile base classes
* Language-level singleton types, and any `static` keyword (section 13)
* Anonymous classes / inline object expressions (use a named class or a lambda — see section 4.3)
* Header constructors — a class never declares parameters on its own declaration line (section 11.4)
* Member hiding — a subclass may not redeclare an inherited field or non-`virtual` method (section 6)
* Construction-control annotations — visibility on `init` does the job (section 11.8)

---

## 16. Summary

Bestie OOP is a **compiler-driven object model** with:

* Early binding by default
* Late binding only by explicit request
* Explicit casting with preserved semantics
* No hidden runtime behavior
* Strong memory and concurrency guarantees

Classes model **identity and structure**.
Protocols model **behavior and capability**.
Casting never changes binding rules.

OOP in Bestie exists to **serve performance, predictability, and correctness** —
never abstraction for its own sake.
