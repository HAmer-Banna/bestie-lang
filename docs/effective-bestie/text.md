# Text

Bestie has one kind of text and two ways to hold it. **`str` looks at text, and `own str` owns it.** With that choice you can parse a large file without an allocation per line, and see in the source where text is copied. The rules are in `core/types.md` §3.

## `str` or `own str`

| Where | Write | Why |
| ----- | ----- | --- |
| A parameter that is read | `name: str` | Every caller can use it, and nothing is copied |
| A parameter that is kept | `own name: str` | The caller decides whether to copy or to give |
| A field of a `class` or `data class` | `own name: str` | The object may live longer than any view |
| A result that is part of an argument | `str` | `trim` and `take` cost nothing |
| A result that is new | `own str` | Somebody has to free it |
| An element or key of a collection | `List<own str>`, `Map<own str, int>` | As for a field |

```bestie
fun domainOf(email: str): str {                     // part of the argument: a view
    val (_, domain) = email.splitOnce("@") ?: return ""
    return domain
}

fun greeting(name: str): own str = "Hello ${name}"  // new text
```

## Copy Once, When You Keep It

Pass views while you work. Copy with `toStr()` at the moment the text is stored:

```bestie
fun readNames(input: str): own List<own str> {
    val own names = List<own str>.new()
    for (line in input.splitLines()) {
        val name = line.trim()                      // a view, no copy
        if (name.isEmpty()) { continue }
        names.add(name.toStr())                     // kept, so copied here
    }
    return names
}
```

`toStr()` is the only spelling for this copy, so searching for it shows where a program copies text.

**When a function keeps text, let it take `own`.** Then the copy is made only if it is needed:

```bestie
class User {
    val own name: str
}

User.new(name: "guest")                             // a literal: no copy at all
User.new(name: line.toStr())                        // a view: the copy is visible
User.new(name: move built)                          // text that you built: handed over
```

If the parameter were `name: str`, the constructor would have to copy in all three cases, and nobody would see it.

A lookup never needs a copy, although the map owns its keys: `ages.get(line.trim())`.

## Text Used in One Call

Text that is built only to be passed on needs no name. The compiler frees it at the end of the statement:

```bestie
log("user ${id} signed in")
if (suffix.toLower() == "png") { … }
```

You cannot keep a view of it, because it is gone after the line:

```bestie
val key = header.toLower().trim()                   // ❌ views text that is freed here

val own lower = header.toLower()                    // ✅ give the text an owner
defer lower.free()
val key = lower.trim()
```

Here `header.trim().toLower()` is better still. It takes the view first and gives you one `own str`, with nothing extra to keep.

## Build Text Once

**One expression allocates once**, however many parts it has. Prefer one interpolation to several steps:

```bestie
val own url = "${base}/users/${id}?page=${page}"
```

**In a loop, use `StringBuilder`:**

```bestie
fun toCsv(names: slice<own str>): own str {
    val own sb = StringBuilder.new()
    defer sb.free()
    for (name in names) {
        sb.append(name)
        sb.append("\n")
    }
    return sb.toStr()
}
```

* For separators between parts, `names.join(", ")` does it in one allocation.
* To send the text and not keep it, use `sb.view()` instead of `sb.toStr()`, and `sb.clear()` before the next one. A server can then write all its answers with one buffer.

## Bytes, Characters, and Letters

`s[i]` is a **byte**, because text is UTF-8 and only bytes can be found in one step. What people call a letter may take several.

| You want | Use |
| -------- | --- |
| To compare, search, or split | `==`, `contains`, `split`. They are always correct on whole text |
| The first few characters | `s.take(5)` |
| Each character | `for (c in s.chars())` |
| A fast parser for an ASCII format | `s[i]`, `s.byteIndexOf`, `s.byteSubstring` |
| The number of characters | `s.charCount()`, which reads the whole text |
| The size in memory or in a file | `s.byteSize()` |

**`s.char(i)` in a loop reads the text again from the start each time.** Loop over `s.chars()` instead.

## In Short

* Take `str`, store `own str`, and copy only when you store.
* If a function keeps the text, let it ask for `own`.
* One expression, one allocation. In a loop, use a builder.
