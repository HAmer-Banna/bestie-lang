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
| `TimeZone` | `data class` | Two small numbers; structural equality is meaningful; immutable, and freely copyable |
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

    fun add(other: Duration): Instant
    fun sub(other: Duration): Instant
    fun sub(other: Instant): Duration
}
```

* Absolute point in time (Unix epoch-relative)
* Time-zone independent
* Suitable for storage, comparison, and serialization
* Always copied — no identity semantics

Protocols implemented: `impl Equable<Instant>, Comparable<Instant>, Hashable<Instant>, Addable<Duration>, Subtractable<Duration>`

```bestie
val a: Instant = ...
val b: Instant = a + Duration.new(60 as Seconds)   // Addable<Duration>: the result is an Instant
val d: Duration = b - a                            // the second sub, see §6
```

---

### 3.2 `Duration`

```bestie
value class Duration {
    seconds: int64
    nanos: int

    const ZERO: Duration = Duration.new(0 as Seconds)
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
Duration.ZERO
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
    date: Date        // the local date
    time: Time        // the local time
    zone: TimeZone
    offset: Duration  // the zone's distance from UTC at this moment

    public init(date: Date, time: Time, zone: TimeZone, change: ClockChange)
    public init exact(date: Date, time: Time, zone: TimeZone): ! LocalTimeError
}

errors LocalTimeError {
    Skipped,          // the clocks went forward over this local time: it never happened
    Repeated          // the clocks went back: this local time happened twice
}

enum ClockChange {
    Before,           // use the offset from before the clock change
    After             // use the offset from after it
}
```

Time zone is **mandatory**. There is no `DateTime` without an explicit zone.

**Local time is not always one moment.** In Berlin, on the last Sunday of October, 02:30 happens twice, and on the last Sunday of March it does not happen at all. A `DateTime` therefore stores its offset, so it always means exactly one moment, and creating one from a local time says what to do in these two cases:

```bestie
val alarm   = DateTime.new(date, time, BERLIN, ClockChange.Before)  // always gives a result
val meeting = try DateTime.exact(date, time, BERLIN)                // fails for a skipped or repeated time
```

`Before` gives the first of two repeated times, and moves a skipped time forward: 02:30 becomes 03:30. `After` gives the second of two repeated times, and moves a skipped time back, to 01:30. In a zone without clock changes, such as UTC, both forms give the same, and `exact` never fails.

**Order and equality.** `<` compares the moments, whatever the zones. `==` compares all fields, so noon in London and 13:00 in Berlin are the same moment but not equal values, and `compareTo` puts two such values in the order of their zones. To ask whether two values are the same moment, compare their instants: `toInstant(a) == toInstant(b)`.

Protocols implemented: `impl Equable<DateTime>, Comparable<DateTime>, Hashable<DateTime>`

Note: `date`, `time`, `zone`, and `offset` carry no `own` or `ref` qualifier because all four are value types (value class or data class). They are embedded inline in the `DateTime` layout with no heap allocation.

---

## 4. Time Zones

### 4.1 `TimeZone`

```bestie
data class TimeZone {
    private val zone: uint16           // the zone's number in the time zone database; 0 for a fixed offset
    private val fixedOffset: Duration  // for a fixed offset only

    @pure public init utc()
    @pure public init of(name: str): ! DateTimeParseError   // InvalidZone when there is no such zone
    @pure public init(offset: Duration)

    fun offsetAt(i: Instant): Duration   // the offset from UTC at that moment
    fun id(): own str                    // "Europe/Berlin", "UTC", or "+05:30"
}
```

```bestie
const BERLIN = TimeZone.of("Europe/Berlin")      // a wrong name is a compile-time error

TimeZone.utc()                                   // UTC
TimeZone.new(Duration.new(19_800 as Seconds))    // always UTC+5:30
```

Rules:

* No implicit local zone. `timeZoneName()` in `bestie.api.os` (§8) gives the name that the machine is set to
* **A named zone has rules, not one offset.** Berlin is one hour ahead of UTC in winter and two in summer. So a `TimeZone` has no `offset` field to read: ask `offsetAt(instant)`, which looks up the rules.
* **The rules are part of the library.** `bestie.lib.datetime` carries the IANA time zone database as constant data, and only a program that uses named zones contains it. The same program therefore gives the same answer on every machine. When a country changes its rules, update the library and rebuild.
* A `TimeZone` holds no text, only a number, so it and `DateTime` stay small and copyable. An `own str` field would make both move-only (`core/memory.md` §4.4). `id()` builds text for a fixed offset; the name of a named zone is constant text, so nothing is allocated for it (`core/types.md` §3)
* Structural equality: two values are equal when they name the same zone or have the same fixed offset
* Which zone the machine is set to is a question for the OS, and the answer is a name to pass to `of`

`utc` and `of` are named constructors (`core/oop.md` §11.12).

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
* `fromInstant` always requires an explicit zone, and takes the offset that the zone has at that instant. It always has a result, because an instant is one moment
* `toInstant` subtracts the stored offset. It looks nothing up and cannot fail

---

## 6. Arithmetic

Arithmetic on moments and lengths of time is written with **operators**. The calendar has its own functions, because a day is not always 24 hours.

| Expression | Result |
| ---------- | ------ |
| `instant + duration`, `instant - duration` | `Instant` |
| `instant - instant` | `Duration`, which may be negative |
| `duration + duration`, `duration - duration`, `-duration` | `Duration` |

```bestie
val deadline = now + Duration.new(30 as Seconds)
val left     = deadline - now
```

`Instant` implements `Addable<Duration>` and `Subtractable<Duration>`. The third form, `instant - instant`, is a second `sub` method (`utils.md` §6.1).

```bestie
fun addDays(d: Date, days: int): Date
fun addMonths(d: Date, months: int): Date        // 31 January + 1 month is the last day of February
fun addTime(t: Time, d: Duration): Time          // wraps around midnight
```

Rules:

* **There is no `+` on a `DateTime`**, because it could mean two things on the day of a clock change. "24 hours later" is `fromInstant(toInstant(dt) + d, dt.zone)`. "The same time tomorrow" is `DateTime.new(addDays(dt.date, 1), dt.time, dt.zone, ClockChange.Before)`.
* Overflow in `Instant`, `Duration`, and `Date` arithmetic is a panic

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
    fun parseDateTime(text: str, zone: TimeZone): DateTime ! (DateTimeParseError | LocalTimeError)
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

Text that contains an offset, as ISO 8601 text usually does, means one moment, and `zone` only says how to show it. Text without one is a local time in `zone`, read as `DateTime.exact` reads it: a skipped or repeated time is an error.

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
