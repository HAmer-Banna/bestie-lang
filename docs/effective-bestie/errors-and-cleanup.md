# Errors and Cleanup

A function can end in three ways besides success, and each has its own form. Choosing the right one tells the caller what to expect. The rules are in `core/exceptions.md`, `core/absence.md`, and `core/lang.md` §23.

## Absent, Error, or Panic

| What happened | Use | Example |
| ------------- | --- | ------- |
| There is nothing, and that is a normal answer | `T ?` | `findUser(id): own User ?` |
| Something failed, and the caller may want to know why | `T ! E` | `open(path, mode): own File ! FsError` |
| The program itself is wrong | `panic` | An index out of range, a broken invariant |

**Ask who made the mistake.** Input, networks, disks, and users are never a reason to panic: they fail in every correct program. A panic ends the whole program, with all the other requests it is serving. Keep it for what only a bug can cause.

**Do not turn a failure into "absent".** If the database is down, `findUser` must not say that the user does not exist. Keep the two apart with `own User ? ! DbError`:

```bestie
val own user = try db.findUser(id) ?: return ApiError.NotFound
```

`try` passes on the failure, and `?:` answers the missing user.

## Handle It Where You Can Decide

At each level there are two honest choices:

* **`try`**: you cannot do anything about it. Pass it on.
* **`catch`**: you know what to do. Use a fallback, try again, or tell the user.

```bestie
val port = text.toInt() catch 8080                       // a sensible fallback

val own page = fetch(url) catch |e| switch (e) {
    case NetworkError.Timeout => return ApiError.TryLater
    case _                    => return ApiError.Unavailable
}
```

**An empty `catch` hides a bug.** `catch |e| { }` is right only during cleanup, when an earlier error is already on its way to the caller. Elsewhere, write down at least what happened.

**An error is a number and carries no text.** The place that knows the details, such as the file name, is where you should log them. Do not log at every level: the same failure then appears five times.

## Design Small Error Sets

* **Give a variant to each thing a caller might do differently.** `NotFound` and `PermissionDenied` lead to different actions. `ReadFailed1` and `ReadFailed2` do not.
* **Translate at a boundary.** A user service that reports `DbError` tells every caller that it uses a database. Map it to the terms of the service (`core/exceptions.md` §3.4). Inside a module, let the errors pass through.
* **State the set in public functions**: `! UserError`. A bare `!` infers it, so a change deep inside can change your API. It is fine in `main` and in private helpers.

## Clean Up in the Next Line

Get something, and say in the very next line how it ends:

```bestie
fun checksum(path: Path): uint64 ! (FsError | ReadError) {
    val own file = try open(path, OpenMode.Read)
    defer file.close()

    return try hashAll(file.address())
}
```

It now runs on every path: at the end, at an early `return`, and when a `try` fails. Several `defer`s run in reverse order, so what was made last goes first.

## `defer` or `errdefer`

Ask whether the object is still yours when the function succeeds:

| On success the object is | Use |
| ------------------------ | --- |
| No longer needed | `defer x.freeDeep()` |
| Returned, or given to somebody | `errdefer x.freeDeep()` |
| Finished in a different way than on failure | `errdefer` for the failure, a call for the success |

```bestie
fun loadTeam(db: ptr<Database>, id: int): own Team ! DbError {
    val own team = Team.new(id: id)
    errdefer team.freeDeep()               // only if a line below fails

    try db.val.readMembers(team.address())
    try db.val.readProjects(team.address())
    return team                            // success: it belongs to the caller
}
```

A transaction is the third case. Both endings are written, and leaving one out does not compile:

```bestie
val own tx = try conn.val.begin(Isolation.Serializable)
errdefer tx.rollback() catch |e| { }

try tx.executeUpdate("…")
try tx.commit()
```

**What needs no `errdefer`:**

* The arguments of a call. In `User.new(email: try …, name: try …)`, the compiler frees the email when the name fails (`core/memory.md` §7.4).
* The fields of an object whose `init` fails (`core/oop.md` §11.6).
* An object that you have already moved. Its `errdefer` no longer applies.

## When Closing Can Fail

Closing a file that you **read** cannot fail in a way that matters, so `defer file.close()` is complete. A **buffered writer** writes its last bytes when it is closed, and those can be lost:

```bestie
val own out = BufferedWriter.new(move file, capacity: 64 * 1024)
errdefer out.close() catch |e| { }         // failed already: the first error counts

try writeRows(out.address(), rows)
try out.close()                            // succeeded so far: this error counts
```

The type tells you which case you have. If `close()` returns `! WriteError`, call it with `try` on the normal path (`api/io.md` §7.2).

## Check at the Edge

Validate when data enters the program, and build a type that cannot be wrong:

```bestie
errors EmailError { Invalid }

data class Email {
    private own text: str

    init parse(input: str): ! EmailError {
        if (not input.contains("@")) { return EmailError.Invalid }
        this.text = input.toStr()
    }
}
```

A function that takes a `ptr<const Email>` needs no check and has no error to return. The more a type guarantees, the fewer `!` there are in the rest of the program.

Use `assert` for what you believe is already true. It is checked in `debug` and `safe` builds and removed in `release`, so never put work or input checks inside one.

## In Short

* Nothing there: `?`. It failed: `!`. The program is wrong: `panic`.
* `try` unless you can decide, and never an empty `catch` on the normal path.
* `defer` if you are done with it, `errdefer` if you hand it on.
