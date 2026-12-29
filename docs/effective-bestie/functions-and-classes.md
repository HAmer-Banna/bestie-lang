# Functions and Classes

Bestie has both free functions and classes, and neither is the "right" style. They do different jobs. The mistake to avoid is mixing them by habit, as Python code often does: some behaviour of a type lives in its class, and the rest in functions beside it. The program works, but **behaviour in a free function cannot be overridden**.

## The Problem

```bestie
open class Shape {
    virtual fun name(): str = "shape"
}
class Circle ext Shape { radius: float64 }
class Square ext Shape { side: float64 }

fun area(s: ptr<const Shape>): float64 {
    if (s.val is Circle as c) {
        return 3.14159 * c.radius * c.radius
    }
    if (s.val is Square as q) {
        return q.side * q.side
    }
    return 0.0
}
```

* A new `Triangle` compiles, and its area is silently `0.0`.
* The author of `Triangle` cannot fix that from outside, because `area` belongs to someone else.
* Every similar function (`perimeter`, `draw`, …) repeats the same chain of tests.

The behaviour depends on the type, so it belongs to the type:

```bestie
abstract class Shape {
    abstract fun area(): float64
}

class Circle ext Shape {
    radius: float64
    override fun area(): float64 = 3.14159 * radius * radius
}

class Square ext Shape {
    side: float64
    override fun area(): float64 = side * side
}
```

A `Triangle` without `area` is now a compile-time error, and a list of mixed shapes calls the right version.

## Choosing

Ask **who decides what the code does**:

| Who decides | Use | Can it vary? |
| ----------- | --- | ------------ |
| Nobody: it is the same for every caller | A free function | No |
| The object's own state | A method | No, unless one of the rows below applies |
| The type, known where the call is compiled | A `protocol` | Yes, at no run-time cost |
| The type of an object that is **stored**: a dependency, a list of mixed types | An `abstract` or `open` class with overridable methods | Yes, through one indirect call |
| One of a fixed set of cases | An `enum` or a `sealed` hierarchy, and an exhaustive `switch` | Yes, and the compiler finds a missing case |
| The caller, for this one call | A callable parameter, `F impl fn(T) -> R` | Yes, inlined |

Use the first row that is true.

## Free Functions

Choose a function when the result depends only on its arguments, and no type would ever want its own version: `clamp(x, low, high)`, `parsePort(text)`, `sort(xs[..])`.

**Do not create a class only to hold functions.** Java needs `StringUtils`; Bestie does not. A function lives in a package, and Bestie has no `static` methods (`core/oop.md` §13.2). The only thing you call on a type is a constructor.

```bestie
class PriceUtils {                                  // ❌ an object with no state
    fun withTax(p: Decimal64, rate: Decimal64): Decimal64 { … }
}

fun withTax(p: Decimal64, rate: Decimal64): Decimal64 { … }     // ✅
```

## Constructors

A function that builds a `Color` from something else belongs to `Color`. Make it a constructor, and give it a name when `new` would not say enough (`core/oop.md` §11.12):

```bestie
Color.new(r: 255, g: 136, b: 0)      // the parts
Color.parse("#ff8800")               // a text format
Color.gray(128)                      // a meaning the numbers do not show
```

If the function may return an existing object, or a different type each time, it is not a constructor. Write a plain function: `openStore(url)`, `sharedLogger()`.

## Methods

Choose a method when the code reads or changes the object's fields, above all when it protects a rule between them. If every caller must remember to update `count` after changing `items`, that code belongs inside the class, with the fields private.

A plain method is final. That is the default because a call that cannot vary is direct and can be inlined.

## Protocols — What a Function Accepts

Choose a protocol when a function works with every type that can do a certain job:

```bestie
fun report(out: ptr<Writer>, msg: str): void ! WriteError {
    try out.val.writeAll(msg[..])
}
```

This `report` writes to a file, a socket, or a buffer in a test. It is compiled for each type that it is called with, so the calls are direct (`core/oop.md` §2.2).

**A protocol cannot be stored.** It is a constraint and has no size, so it is not the type of a field or of a list element (`core/memory.md` §10.1.4). A class that wraps one object and calls it often takes a type parameter instead, as `BufferedWriter<S impl Writer>` does. Everything else that is stored is the next section.

## Abstract Classes — What an Object Stores

Choose an abstract class for a dependency that is kept in a field and that a test, or another configuration, needs to replace:

```bestie
abstract class UserRepository {
    abstract fun find(id: int): own User ?
}

class UserService {
    val ref users: UserRepository

    fun greeting(id: int): own str {
        val own user = users.find(id) ?: return "Hello, guest"
        defer user.freeDeep()
        return "Hello, ${user.name}"
    }
}
```

The program passes a repository that uses a database, and a test passes one that uses a list (`lib/test.md` §4). If `UserService` called a free function `findUser(id)` instead, no test could replace it.

* `UserService` is one type, whichever repository it holds. With `UserService<R impl UserRepository>`, everything that stores a service would have to name `R` as well.
* A call costs one indirect call. When a program contains only one repository, the compiler may call it directly (`core/memory-layout.md` §7.3).

**The same tool holds mixed types in one collection.** A scene with circles and squares in one `List` needs an abstract or open base.

* Keep such a base small: the methods that vary, and no fields. A class has only one base, so do not use it up for shared code that a function could hold.
* An overridable method cannot be generic or take a protocol. Pass it a callable view or an abstract class instead (`core/oop.md` §6.1).
* Mark a class `open` when you have **designed** it to be extended, not in case someone wants to.
* Mark as `virtual` only the methods a subclass should replace. Each such call goes through the object's type.
* Without `virtual`, a method cannot be overridden, just like a free function.

## Enums — When the Cases Are Fixed

Classes make it easy to add a **type**. Enums make it easy to add an **operation**. When the cases rarely change and the operations often do, an `enum` with free functions is the better design:

```bestie
enum Expr {
    Number(float64),
    Add(own AddNode),
    Negate(own NegateNode)
}

class AddNode { left: Expr; right: Expr }
class NegateNode { operand: Expr }

fun evaluate(e: ptr<const Expr>): float64 = switch (e.val) {
    case Expr.Number(val x) => x
    case Expr.Add(val n)    => evaluate(n.left.address()) + evaluate(n.right.address())
    case Expr.Negate(val n) => -evaluate(n.operand.address())
}

fun print(e: ptr<const Expr>): own str { … }     // one more exhaustive switch
```

An `enum` is stored in place, so it cannot contain itself. The cases that have parts keep them in small node classes, which the enum owns. `expr.freeDeep()` frees the whole tree.

This looks like the first example, but it is safe. The `switch` in each function must cover every case, so a new `Multiply` is an error in every function that forgets it. The `if (s is …)` chain gave no such error.

## Sealed Hierarchies — Fixed Cases That Share Behaviour

A `sealed` hierarchy is between the two. Its cases are fixed like those of an `enum`, but each one is a class, with fields of its own and methods that vary:

```bestie
sealed Payment permits CardPayment, BankTransfer

abstract class Payment {
    abstract fun fee(): Decimal64                       // varies with the type
}
class CardPayment ext Payment  { … }
class BankTransfer ext Payment { … }

fun describe(p: ptr<const Payment>): own str = switch (p.val) {
    case CardPayment as c  => "card ending in ${c.lastDigits}"
    case BankTransfer as b => "transfer from ${b.iban}"
}
```

The `switch` needs no `_`, so a new kind of payment is an error in `describe` until you handle it (`core/oop.md` §12.1).

| | `enum` | `sealed` hierarchy | Open hierarchy |
| - | ------ | ------------------ | -------------- |
| Who adds cases | You, in one place | You, in the same file | Anyone |
| Exhaustive `switch` | Yes | Yes | No, it needs `case _` |
| Stored | In place | As objects | As objects |
| Passed | Copied or moved | By pointer or moved | By pointer or moved |

Start with an `enum`. Choose `sealed` when the cases have identity, are changed after they are created, or have many methods that vary.

## Which Kind of Class

When you have decided on a type, ask what it **is**:

| It is | Use | Example |
| ----- | --- | ------- |
| A few numbers that belong together | `value class` | `Point`, `Duration`, `Color` |
| A fact: it never changes, and two with the same content are the same | `data class` | A database row, a message, a request body |
| One of several alternatives | `enum` | `Expr`, a state, a command |
| A thing that changes, or that holds a resource | `class` | A list, a file, a service |
| Something large that is built once and read by many threads | `immutable class` | Configuration, a lookup table |

* **`value class` and `data class` are stored in place.** A `List<Point>` is one block of memory. A list of `class` objects holds pointers.
* **A `value class` owns nothing**, so it is always copied freely. It may hold a view, such as a `str`, and is then a view itself.
* **A `data class` may own text.** It is then moved instead of copied, and passed as `ptr<const T>` like an object (`core/memory.md` §4.4).
* **A `class` has identity.** It is never copied, so choose it when "the same one" and "an equal one" are different things.
* `open` and `abstract` are for the case above: a design in which others replace behaviour.

[Passing and owning](passing-and-owning.md) says how to hand each of them to a function.

## Extension Functions Are Still Functions

An extension reads like a method:

```bestie
fun str.initials(): own str { … }

"Ada Lovelace".initials()
```

It is a free function with different call syntax. It cannot be overridden, it does not make a type implement a protocol, and it cannot repeat a member that the type already has (`core/fp.md` §11). Use one to add a convenience to a type you do not own. Do not use one for behaviour that a subclass or another implementation should be able to change.

## Checklist

* A function that tests its argument with `is` probably wants to be a method.
* A class with no fields probably wants to be a few functions.
* A function that a test needs to replace wants to be a method of an abstract class that the caller stores, or a callable parameter.
* An abstract class that is only ever a parameter, and never stored, probably wants to be a protocol.
* A `class` whose fields never change, and that is compared by its content, probably wants to be a `data class`.
* An `open` class with one subclass and no test double probably wants to be one class.
* An extension you wish you could override wants to be a member.
