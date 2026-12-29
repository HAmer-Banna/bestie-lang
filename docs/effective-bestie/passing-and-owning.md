# Passing and Owning

Every object in Bestie has **one owner**, and every signature says what a function does with what it is given: look, change, or take. A backend programmer can read a service this way, and a system programmer a driver, with the same three forms. The full rules are in `core/memory.md` §5 to §7.

## Four Ways to Pass

Ask what the function does with the value:

| The function | Parameter | Call |
| ------------ | --------- | ---- |
| Uses a small value | `p: Point` | `f(p)` |
| Looks at an object | `u: ptr<const User>` | `f(u.address())` |
| Changes an object | `u: ptr<User>` | `f(u.address())` |
| Keeps or frees an object | `own u: User` | `f(move u)` |

```bestie
class Item {
    val own name: str
    val price: int
}

class Cart {
    val own items: List<own Item> = List<own Item>.new()
    var discount: int = 0
}

fun total(cart: ptr<const Cart>): int {               // looks
    var sum = 0
    for (item in cart.val.items) { sum += item.price }
    return sum - cart.val.discount
}

fun applyVoucher(cart: ptr<Cart>, amount: int) {      // changes
    cart.val.discount += amount
}

fun addItem(cart: ptr<Cart>, own item: Item) {        // takes the item, changes the cart
    cart.val.items.add(move item)
}

fun main() {
    val own cart = Cart.new()
    defer cart.freeDeep()

    addItem(cart.address(), Item.new(name: "tea", price: 450))
    applyVoucher(cart.address(), 50)
    println("${total(cart.address())}")
}
```

You can follow the objects in `main` without reading the three functions. `cart` is still ours after each call, and the item belongs to the cart.

**A `class` is never copied**, so `fun total(cart: Cart)` does not compile. If you really want a second object, write `cart.deepCopy()`, and the cost is visible.

## Start with `ptr<const T>`

Most functions only look. Begin there, and ask for more when the body needs it:

1. **`ptr<const T>`** works for every caller, also for one that has only a read-only pointer itself.
2. **`ptr<T>`** when the function changes the object.
3. **`own T`** only when the function keeps the object or ends its life.

Taking `own` "to be safe" is the common mistake. The caller then has to give up an object that you only read:

```bestie
fun printUser(own u: User) { … }          // ❌ the caller loses its user, and you must free it
fun printUser(u: ptr<const User>) { … }   // ✅
```

When the behaviour belongs to the type, write a method. `cart.total()` needs no `.address()`, because the object is already named in front of the dot ([Functions and classes](functions-and-classes.md)).

**For sequences, take a view.** `xs: slice<int>` accepts an array, part of an array, and a list with `list[..]`. `ptr<const List<int>>` accepts only a list. For text, take `str` ([Text](text.md)).

## Who Frees It

Whoever owns it when it is no longer needed. There are four ways to end an obligation, and one of them must happen on every path:

| You | Write |
| --- | ----- |
| Are done with it | `defer x.freeDeep()`, right after you get it |
| Give it to somebody | `move x` into an `own` parameter, a field, or a collection |
| Return it | `return x` |
| Finish it with its own method | `file.close()`, `tx.commit()` |

Forgetting is a compile-time error, and so is doing it twice.

**`freeDeep()` or `free()`?** `freeDeep()` frees the object and everything it owns, and is nearly always what you want. `free()` frees the object alone, and compiles only when nothing it owns is left. Use it when you have moved the parts out, as when you take a node out of a linked list.

## Fields: `own`, `ref`, or `ptr`

| The object | Declares |
| ---------- | -------- |
| Is responsible for the other one | `val own items: List<own Item>` |
| Uses one that somebody else owns, and that lives longer | `val ref users: UserRepository` |
| May have none at the moment | `var own session: Session ?` |
| Does low-level work with addresses | `next: ptr<Block> ?` |

**Draw the ownership as a tree.** Each object has one parent that owns it, and every other link is a `ref`. If two objects seem to own a third, one of these is usually true:

* One of them only uses it. Make that one a `ref`.
* Something above both should own it. `main` often does ([Dependency injection](examples/dependency-injection.md)).
* It is a small fact, and each can have its own copy. Make it a `value class`, or a `data class` that owns nothing.

A field that holds an object is replaced with `swap`, or by moving the old object out first. A plain assignment would lose it, and is an error (`core/memory.md` §5.2.1).

## Objects in Collections

A `List<own User>` owns its users. Reading one gives a pointer, and taking one out makes you the owner:

```bestie
if (val u = users.first()) { println(u.val.name) }      // looks: u is a ptr<User>
for (u in users) { println(u.name) }                    // looks: u is the object itself

val own last = users.removeLast() ?: return             // takes: now you must free it
defer last.freeDeep()
```

Adding to a list can move its buffer. Pointers to the **users** stay valid, because the list holds references to them. A pointer to an **element of a `List<int>`** does not, so do not keep one while the list grows (`lib/collections.md` §2a.2).

## What the Compiler Does Not Check

**A pointer that is kept.** Passing a pointer down into calls is always safe, since the caller waits. Storing one in a field, a collection, or another thread is a promise that the object lives longer. Three habits make the promise easy to keep:

* Create the object that is used before the object that uses it. `defer` then frees them in the right order.
* Say it with `ref`, so that a reader sees that somebody else is the owner.
* Give an object to a thread with `move` where you can. Then nobody else has it.

**Two pointers that write to one object.** Between threads, use the types of `lib/concurrency.md`.

## In Short

* Look with `ptr<const T>`, change with `ptr<T>`, take with `own`.
* Write the `defer` in the line after the object.
* One owner for each object, and `ref` for everyone else.
* A signature with `own` is a sentence: "this is mine now".
