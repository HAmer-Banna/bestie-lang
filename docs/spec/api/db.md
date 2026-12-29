# bestie.api.db — Database API

This document defines the **Bestie Standard Database API (`bestie.api.db`)**.

`bestie.api.db` provides **low-level, explicit access to relational stores**. It is the layer an ORM is built on, not an ORM.

---

## 1. Scope and Non-Goals

### 1.1 What This API Provides

* The protocols that every database driver implements: connection, transaction, cursor, row, and prepared statement
* Parameterized query execution
* Typed column values, including SQL `NULL`
* Streaming result cursors
* Explicit transactions that cannot be silently abandoned
* Prepared statements

### 1.2 What This API Does *Not* Provide

* ORM abstractions — a job for third-party packages built with `core/metaprogramming.md`
* ActiveRecord patterns
* Caching layers
* Async query frameworks
* Migration DSLs
* A SQL parser or dialect abstraction — the query string is passed to the server as written, with the placeholders of that server (`?` in this document, `$1` for PostgreSQL)
* Drivers. Each one is a package of its own, and so is the function that connects
* Connection pools

---

## 2. Design Principles

1. **Connections are explicit**
2. **Transactions are explicit, and the compiler enforces that they end**
3. **Values are typed** — a database column is not a string
4. **Results stream** — a result set is not materialized unless you ask
5. **Parameters are bound, never interpolated**
6. **Errors are typed and explicit**
7. **Protocols for what a driver supplies, enums for closed value sets** — every call goes straight to the driver, with no layer between

---

## 3. Namespacing

```text
bestie.api.db
```

---

## 4. Class Kinds and Ownership Rationale

| Type | Kind | Why |
| ---- | ---- | --- |
| `DbConnection` | `protocol` | Each driver has its own class for it, such as `PgConnection`. It owns a socket or a file, and the session. |
| `DbTransaction` | `protocol` | The transaction in progress. Its methods consume it, so only a class can implement it. |
| `DbStatement` | `protocol` | A prepared statement, which must be released. |
| `DbCursor` | `protocol` | The position in a streaming result. |
| `Row` | `protocol` | The current row. A driver implements it as a `value class` that views the cursor's buffer. |
| `DbValue` | `enum` | A column holds one of a closed set of types. It owns nothing: text and blobs are views. Exhaustive `switch` forces every caller to handle every column type. |
| `DbProblem` | `class` | What the server said about a failure. |
| `Isolation` | `enum` | A closed set of isolation levels. |

**Why protocols.** Drivers come from different packages, and there are no classes here that they could fill in. A function takes `conn: ptr<DbConnection>` and is compiled for the driver that it is called with (`core/memory.md` §10.1.4), so a call costs what the driver's own call costs. A **field** names the driver's class: `val ref db: PgConnection`. Changing the database then means changing the names of the types, which is a small part of that work, because SQL differs as well.

A connection, a cursor, and a statement are ended with `close()`, which consumes them (`io.md` §7.2). A transaction is ended by `commit()` or `rollback()` (§8), which is what makes an abandoned transaction a **compile-time error** rather than a leaked lock.

---

## 5. Values

### 5.1 `DbValue`

```bestie
enum DbValue {
    Integer(int64),
    Real(float64),
    Decimal(Decimal128),       // NUMERIC — exact, for money
    Bool(bool),
    Text(str),                 // a view of the text
    Blob(slice<byte>),         // a view of the bytes, not a copy
    Date(Date),
    Time(Time),
    DateTime(Date, Time),      // a date and time with no time zone
    Instant(Instant),          // a point in time
    Other(str)                 // any other type, in the server's own notation

    fun toStr(): own str       // for messages and logs
}
```

`Decimal128` is from `bestie.lib.math`, and the date types are from `bestie.lib.datetime`. A UUID, a JSON document, or a type that only one server has arrives as `Other`, with its text as the server writes it. A driver may offer more for the types it knows.

A `DbValue` **owns nothing**, so it is freely copyable and is never freed. `Text`, `Blob`, and `Other` are views of bytes that live somewhere else: in the cursor's buffer for a result, or in the caller's memory for a parameter. That makes `DbValue` itself a view (`core/types.md` §6), and the compiler checks two things:

* A value read from a row cannot be used after the cursor has moved on.
* A `DbValue` cannot be stored in a `class` or a `List`. Take out what you need: a number is copied out as usual, `text.toStr()` makes an owned copy of text, and `bytes.toList()` one of a blob.

### 5.2 SQL `NULL` is absence

`NULL` is not a `DbValue` variant. A nullable column is `DbValue ?`, and so is a parameter that may be `NULL`:

```bestie
val name : DbValue ? = try row.get("name")
try conn.val.executeUpdate("UPDATE users SET phone = ? WHERE id = ?", absent, DbValue.Integer(id))
```

SQL `NULL` means *this column has no value*, which is exactly what `T ?` means in Bestie (`core/absence.md`). Adding a `DbValue.Null` variant would create a second absence vocabulary alongside the one core already has, and callers would have to handle both.

---

## 6. Connections

```bestie
protocol DbConnection {
    fun execute(sql: str, val params: DbValue ? ...): own DbCursor ! DbError
    fun executeUpdate(sql: str, val params: DbValue ? ...): int64 ! DbError
    fun prepare(sql: str): own DbStatement ! DbError
    fun begin(level: Isolation): own DbTransaction ! DbError
    fun lastProblem(): ptr<const DbProblem> ?      // details of the latest failure (§10.1)
    fun close(own this): void
}
```

Each driver has a function that connects, with the options of that database:

```bestie
import postgres                       // a driver package; its names are only an example

val own conn = try postgres.connect("postgres://localhost/shop")
defer conn.close()
```

* `execute` returns a streaming cursor; `executeUpdate` returns the number of affected rows for statements that produce none.
* The parameters are passed on the stack, so binding them allocates nothing. A blob parameter is a view as well: `DbValue.Blob(image[..])` sends the bytes from where they are. When the number of parameters is known only at run time, pass a slice: `execute(sql, values[..])` (`core/fp.md` §9).
* A connection does one thing at a time. While a cursor is open, another call on the same connection is `DbError.Busy`, unless the driver's documentation says that it can do both.
* A `DbConnection` is **not** thread-safe. Move it into the thread or fiber that uses it, or guard it with a `Lock`.
* **Cursors, statements, and transactions point to their connection**, so they must end before it does. `defer`, written right after each is created, gives this order by itself.

### 6.1 Parameters are bound, never interpolated

Every execution path takes values separately from the SQL text:

```bestie
val own cur = try conn.execute("SELECT id, email FROM users WHERE name = ?", DbValue.Text(userInput))
defer cur.close()
```

Interpolating a value into the SQL string is possible — nothing can stop string concatenation — but there is no reason to do it. Binding is as short, needs no quoting, and is the only way that is safe against SQL injection.

---

## 7. Results

### 7.1 `DbCursor` — results stream

```bestie
protocol DbCursor {
    fun next(): Row ? ! DbError               // a view, valid until the next call
    fun columnCount(): int
    fun columnName(index: int): str
    fun close(own this): void
}
```

`next()` returns **a row, a clean end of results, or a failure** — three distinct outcomes, which is the `T ? ! E` shape (`core/types.md` §8.4). That makes a cursor a fallible iterator, consumed with `try for` (`core/lang.md` §13):

```bestie
fun listUsers(conn: ptr<DbConnection>): void ! DbError {
    val own cur = try conn.val.execute("SELECT id, email FROM users")
    defer cur.close()

    try for (row in cur) {
        println("${try row.getInt("id")} ${try row.getText("email")}")
    }
}
```

**A row is a view of the cursor's buffer**, as a line is a view of a `TextReader` (`io.md` §6.2). Nothing is allocated per row and nothing is freed. Using a row, or text read from it, after the cursor has moved on is a compile-time error, so copy what must stay.

A result set is **never** materialized into a list on your behalf. A query returning ten million rows streams ten million times through that loop and holds one row at a time. To materialize deliberately, collect the rows yourself.

### 7.2 `Row`

```bestie
protocol Row {
    fun getAt(index: int): DbValue ? ! DbError
    fun indexOf(column: str): int ! DbError

    // written with the two above
    fun get(column: str): DbValue ? ! DbError
    fun getInt(column: str): int64 ! DbError
    fun getReal(column: str): float64 ! DbError
    fun getBool(column: str): bool ! DbError
    fun getText(column: str): str ! DbError
}
```

`get` has three outcomes: the value, `NULL` (absent), or `DbError.NoSuchColumn` (a failure — asking for a column the query did not select is a bug, not a missing value).

`getInt` and the others are for a column that has one type and is never `NULL`, which is most columns. A `NULL` is then `DbError.UnexpectedNull`, and another type is `DbError.TypeMismatch`. Nothing is converted.

A name is looked up among the columns on each call. In a loop over very many rows, call `indexOf` for the first row and `getAt` afterwards.

For everything else, reading a value is an ordinary `switch`:

```bestie
val v = try row.get("age") ?: return

switch (v) {
    case DbValue.Integer(val n) => useAge(n)
    case DbValue.Text(val s)    => useAge(s.toInt() catch |e| return DbError.TypeMismatch)
    case _                      => return DbError.TypeMismatch
}
```

Reading a blob copies nothing. Copy it only if it has to outlive the row:

```bestie
try for (row in cur) {
    val v = try row.get("photo") ?: continue
    if (v is DbValue.Blob(val bytes)) {
        checksum.update(bytes)             // read in place
        photos.add(bytes.toList())         // photos: List<own List<byte>> — an owned copy
    }
}
```

---

## 8. Transactions

```bestie
enum Isolation {
    ReadUncommitted,
    ReadCommitted,
    RepeatableRead,
    Serializable
}

protocol DbTransaction {
    fun execute(sql: str, val params: DbValue ? ...): own DbCursor ! DbError
    fun executeUpdate(sql: str, val params: DbValue ? ...): int64 ! DbError

    fun commit(own this): void ! DbError
    fun rollback(own this): void ! DbError
}
```

* A call on the connection itself, while a transaction is open, belongs to that transaction, because the server has one session. Use `tx` so that the code says so.
* When `commit` fails, the transaction has ended without effect, unless the error is `ConnectionFailed` or `Timeout`. Then nobody knows whether the server committed, and only a query on a new connection can tell.

### 8.1 An abandoned transaction is a compile-time error

`commit` and `rollback` **consume** the transaction (`core/oop.md` §9.1.1). Because `begin()` returns an `own DbTransaction`, that ownership obligation must be discharged exactly once before the binding leaves scope (`core/memory.md` §7.3) — and the only two things that discharge it are committing and rolling back. A driver's class declares a `private deinit()`, so `free()` and `freeDeep()` cannot do it (`core/oop.md` §9.1.1).

```bestie
fun transfer(conn: ptr<DbConnection>, from: int64, to: int64, amount: int64): void ! DbError {
    val own tx = try conn.val.begin(Isolation.Serializable)
    errdefer tx.rollback() catch |e| { }     // runs only if a step below fails

    try tx.executeUpdate("UPDATE accounts SET balance = balance - ? WHERE id = ?",
                         DbValue.Integer(amount), DbValue.Integer(from))
    try tx.executeUpdate("UPDATE accounts SET balance = balance + ? WHERE id = ?",
                         DbValue.Integer(amount), DbValue.Integer(to))

    try tx.commit()
}
```

Forgetting the final `commit()` is not a runtime bug that shows up as a held lock in production — it is:

```
error: ownership of 'tx' is not discharged before scope exits
```

This is the single strongest argument for explicit ownership in this API. Languages with garbage collection cannot make this check; languages with RAII make it by silently rolling back at scope exit, which hides the mistake instead of reporting it. Bestie refuses to guess what an unfinished transaction meant and refuses to compile it.

`defer tx.rollback()` is **not** the idiom here: it would also run after a successful commit, which is a double discharge, and the compiler rejects it. `errdefer` runs only when the function fails, and no longer applies once `commit` has consumed `tx` (`core/lang.md` §23.5).

---

## 9. Prepared Statements

```bestie
protocol DbStatement {
    fun execute(val params: DbValue ? ...): own DbCursor ! DbError
    fun executeUpdate(val params: DbValue ? ...): int64 ! DbError
    fun close(own this): void
}
```

* The statement owns a server-side handle and must be closed
* It points to the connection that prepared it, so close it first (§6). When the server has ended the session, using the statement is `DbError.Closed`
* Re-executing with different parameters is the point — prepare once outside a loop, execute inside it

---

## 10. Error Model

```bestie
errors DbError {
    ConnectionFailed,
    Closed,             // the server has ended the session
    Busy,               // a cursor of this connection is still open
    Timeout,
    Cancelled,          // the waiting fiber was cancelled (`lib/concurrency.md` §3.6)
    SyntaxError,        // the server rejected the SQL
    ConstraintViolation,
    NoSuchColumn,
    TypeMismatch,
    UnexpectedNull,
    Deadlock,
    PermissionDenied,
    ServerError         // anything else; `lastProblem()` has the details
}
```

Rules:

* No exceptions, no implicit retries — a `Deadlock` is returned to you, and whether to retry is your policy
* No exception is made for "no rows": a query matching nothing yields a cursor whose first `next()` is absent, which is success
* Connection-level failures do not roll back on your behalf. If the server drops the connection mid-transaction, the transaction is gone server-side and `commit()` returns `ConnectionFailed`

### 10.1 What the Server Said

An error in Bestie is one number (`core/exceptions.md`), so the message of the server is kept beside it:

```bestie
class DbProblem {
    val own message: str
    val own code:    str          // the SQLSTATE or the server's own number; empty when there is none
    val own detail:  str ?        // such as the name of the violated constraint
    val position:    int ?        // where in the SQL text
}
```

```bestie
conn.val.executeUpdate(sql) catch |e| {
    if (val p = conn.val.lastProblem()) { log("${p.val.code}: ${p.val.message}") }
    return e
}
```

The connection keeps the details of its latest failure until its next call, including failures of its transactions, statements, and cursors. A call that succeeds stores nothing. The message can contain data of the user, so log it, but do not send it to a client.

---

## 11. Relationship to Other APIs

* `bestie.api.network` — drivers connect over sockets from that package
* `bestie.api.io` — a driver that sends or receives large blobs in pieces uses its `Reader` and `Writer`
* ORMs and query builders — third-party packages build on this one; nothing here knows they exist

Driver implementations for specific servers (PostgreSQL, SQLite, MySQL) are **separate packages**, not part of this API. This document defines the shape every driver presents. A driver that must wait uses `bestie.api.network`, and so parks a fiber. One that reads files itself, such as SQLite, holds the thread (`fs.md` §11).

---

## 12. Summary

`bestie.api.db` provides low-level database access with five properties that distinguish it from a thin binding:

* **Values are typed.** `DbValue` is an enum with an exhaustive `switch`, not a stringified map, and SQL `NULL` reuses `T ?` rather than inventing a second absence.
* **Results stream.** A cursor is a fallible iterator (`Row ? ! DbError`), and a row is a view of its buffer. A large result set never materializes unless you materialize it.
* **Transactions cannot be abandoned.** `commit` and `rollback` consume the transaction, so forgetting both is a compile-time leak error rather than a lock held in production.
* **Parameters are bound.** They are extra arguments of the call, `NULL` included, so binding is never more work than interpolating would be.
* **Drivers are packages.** They implement protocols, and calls to them are direct.

It is a **foundation for higher-level ORM or query frameworks**, and prescribes none of them.
