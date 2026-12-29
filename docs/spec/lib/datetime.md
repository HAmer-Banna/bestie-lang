# bestie.lib.datetime — Date, Time, and Time Zones

This document defines **Bestie Standard Date & Time Library (`bestie.lib.datetime`)**.

Datetime belongs to **lib**, not `api`, because:

* Time is a logical concept, not an OS primitive
* The API is portable and deterministic
* OS clocks are accessed via `bestie.api.os`

---

## 1. Design Principles

1. **Explicit time zones**
2. **No implicit locale**
3. **Immutable values**
4. **Clear separation of concepts**
5. **No hidden global state**

---

## 2. Class Kinds and Ownership Rationale

Every type in this library has an explicit class kind. The rationale is:

| Type | Kind | Reasoning |
| ---- | ---- | --------- |
| `Instant` | `value class` | Two integer fields; always inlined; no identity |
| `Duration` | `value class` | Same shape and purpose as `Instant` |
| `Date` | `value class` | Three ints; lightweight; inlined everywhere |
| `Time` | `value class` | Four ints; same reasoning |
| `TimeZone` | `data class` | Two small fields; structural equality is meaningful (same zone + offset = same value); immutable, and freely copyable |
| `DateTime` | `data class` | Composite of value types; structural equality correct; immutable |
| `DateTimeFormatter` | `class` | Stateful (holds parse/format pattern); has identity |

**Field ownership:** All fields across `Instant`, `Duration`, `Date`, `Time`, `TimeZone`, and `DateTime` are value types — either primitives or other value/data classes. No field carries an `own` or `ref` qualifier. There is no heap allocation in any of these types; ownership accounting is not needed. `DateTimeFormatter` owns its pattern, an `own str`.

---

## 3. Core Types

### 3.1 `Instant`

```bestie
value class Instant {
    seconds: int64
    nanos: int
}
```

* Absolute point in time (Unix epoch-relative)
* Time-zone independent
* Suitable for storage, comparison, and serialization
* Always copied — no identity semantics

Protocols implemented: `impl Equable<Instant>, Comparable<Instant>, Hashable<Instant>, Addable<Duration>, Subtractable<Duration>`

```bestie
val a: Instant = ...
val b: Instant = a + Duration.new(60 as Seconds)   // Addable<Duration>
val d: Duration = b - a                             // see Arithmetic section
```

---

### 3.2 `Duration`

```bestie
value class Duration {
    seconds: int64
    nanos: int
}
```

* Represents elapsed time — no calendar semantics
* Always copied
* Negative durations are valid

Protocols implemented: `impl Equable<Duration>, Comparable<Duration>, Hashable<Duration>, Addable<Duration>, Subtractable<Duration>, Negatable`

Construction distinguishes units with **newtypes** rather than named constructors, so ordinary overload resolution applies and the unit travels with the value (`core/oop.md` §11.12):

```bestie
type Seconds as int64
type Millis  as int64
type Nanos   as int64

Duration.new(30 as Seconds)
Duration.new(500 as Millis)
Duration.new(1_000 as Nanos)
```

A bare `Duration.new(30)` is a compile-time error — `int64` is not one of the unit types, so there is no ambiguity about what `30` means.

---

### 3.3 `Date`

```bestie
value class Date {
    year: int
    month: int    // 1–12
    day: int      // 1–31
}
```

* Calendar date — no time, no zone
* Month and day are 1-based
* Out-of-range values are a panic (invariant violation)

Protocols implemented: `impl Equable<Date>, Comparable<Date>, Hashable<Date>`

---

### 3.4 `Time`

```bestie
value class Time {
    hour: int     // 0–23
    minute: int   // 0–59
    second: int   // 0–59
    nanos: int    // 0–999_999_999
}
```

* Time of day — no date, no zone
* Out-of-range values are a panic

Protocols implemented: `impl Equable<Time>, Comparable<Time>, Hashable<Time>`

---

### 3.5 `DateTime`

```bestie
data class DateTime {
    date: Date        // value class — embedded by value, no own/ref
    time: Time        // value class — embedded by value, no own/ref
    zone: TimeZone    // data class — embedded by value, no own/ref
}
```

Time zone is **mandatory**. There is no `DateTime` without an explicit zone.

Protocols implemented: `impl Equable<DateTime>, Comparable<DateTime>, Hashable<DateTime>`

Note: `date`, `time`, and `zone` carry no `own` or `ref` qualifier because all three are value types (value class or data class). They are embedded inline in the `DateTime` layout with no heap allocation.

---

## 4. Time Zones

### 4.1 `TimeZone`

```bestie
data class TimeZone {
    val zone: uint16     // the zone's number in the time zone database
    val offset: Duration // base UTC offset — embedded by value, no own/ref

    fun id(): str        // IANA identifier, e.g. "America/New_York" or "UTC"
}
```

Rules:

* No implicit local zone
* UTC must be explicit: `TimeZone.utc()` or a zero-offset `TimeZone.new(...)`
* Platform-specific zones (with DST rules) are loaded via `bestie.api.os` and wrapped in a `TimeZone`
* Structural equality: two `TimeZone` values with the same `zone` and `offset` are equal
* **A `TimeZone` holds no text.** It keeps a number, and `id()` returns a view of the name in the time zone database, which is never freed while the program runs. This keeps `TimeZone` and `DateTime` small and copyable; an `own str` field would make both move-only (`core/memory.md` §4.4)
* `offset` is a `Duration` (value class — embedded inline)

Construction:

```bestie
TimeZone.utc()                                 // UTC — a zero-offset zone
TimeZone.new(Duration.new(19_800 as Seconds))  // fixed offset, e.g. UTC+5:30
```

`utc` is a named constructor (`core/oop.md` §11.12). It builds the same value as a zero offset does, and says so.

---

## 5. Conversions

Conversions are **free functions**, not methods. They are pure computations on value types with no associated state.

```bestie
fun toInstant(dt: DateTime): Instant
fun fromInstant(i: Instant, zone: TimeZone): DateTime
```

Rules:

* Conversions are explicit and loss-aware
* No implicit time zone injection
* `fromInstant` always requires an explicit zone

---

## 6. Arithmetic

Arithmetic is provided as **free functions** and via **protocol operator overloads** on the value types.

```bestie
// Free functions
fun add(i: Instant, d: Duration): Instant
fun diff(a: Instant, b: Instant): Duration
fun addDate(d: Date, days: int): Date
fun addTime(t: Time, d: Duration): Time

// Equivalent operator forms (via Addable/Subtractable impls)
val later: Instant = instant + duration     // Instant.add(Duration)
val elapsed: Duration = t2 - t1            // diff(t2, t1)
```

Rules:

* Calendar math is explicit — no hidden DST adjustments
* `diff` always returns a `Duration` (may be negative)
* Overflow in `Date`/`Time` arithmetic is a panic

**Class vs function:** All arithmetic operations are free functions or protocol impls on value types. No arithmetic belongs to a class because no state is required. `DateTimeFormatter` is the only class in this library; it exists because formatting requires a stateful pattern.

---

## 7. Formatting & Parsing

```bestie
errors DateTimeParseError {
    InvalidFormat,
    OutOfRange,
    InvalidZone,
    InvalidPattern      // the pattern given to ofPattern is malformed
}

class DateTimeFormatter {
    @pure public init iso8601()
    @pure public init ofPattern(own pattern: str): ! DateTimeParseError

    fun format(dt: DateTime): own str
    fun parseDateTime(text: str, zone: TimeZone): DateTime ! DateTimeParseError
}
```

`DateTimeFormatter` is a `class` (not `value class` or `data class`) because:

* It holds a stateful format pattern string
* It has identity (two formatters with the same pattern are distinct objects)
* Parsing is a stateful, fallible operation

Both constructors are named (`core/oop.md` §11.12), because `new("yyyy-MM-dd")` would not say that the text is a pattern. There is no `.new`:

```bestie
const LOG_TIME = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")    // checked at compile time

val own iso = DateTimeFormatter.iso8601()
val own fmt = try DateTimeFormatter.ofPattern(config.dateFormat.toStr())  // known only at run time
```

```bestie
val own text = fmt.format(dt)
val parsed = fmt.parseDateTime(text, zone) catch |err| { ... }
```

---

## 8. Immutability Guarantee

All datetime value types (`Instant`, `Duration`, `Date`, `Time`, `DateTime`, `TimeZone`) are:

* Immutable — no `var` fields
* Value-based — copied on assignment
* Thread-safe — safe to share across threads without synchronization
* Heap-free — no allocation involved in holding or passing them

`DateTimeFormatter` is a class with identity. It is immutable after construction (pattern is fixed) and may be freely shared.

---

## 9. Intentional Non-Features

This library intentionally avoids:

* Implicit system time
* Global clocks
* Locale-dependent formatting
* Constructors with an unstated unit — `Duration.new(30)` does not compile (§3.2)
* Magical "now" calls

System time comes from `bestie.api.os`.

---

## 10. Summary

`bestie.lib.datetime` is:

* Explicit
* Predictable
* Time-zone safe
* Free from OS leakage

It treats time as **data**, not magic.

Value types (`Instant`, `Duration`, `Date`, `Time`, `DateTime`, `TimeZone`) are all stack-allocated, inline-embedded, and carry no ownership burden. `DateTimeFormatter` is the single class — the only type that requires identity and internal state.
