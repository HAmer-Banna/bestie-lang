# Example: Row Mapping

> **An example, not part of Bestie.** It shows how to build this with public features; see the [index](../README.md).

`bestie.api.db` returns rows of typed values. Turning a row into a `User` is repetitive, and it is the part of an ORM most programs want. This example generates that part and leaves the SQL to you.

## 1. Declaring

```bestie
import example.rows

@Table("users")
data class User {
    @Id id: int64
    own email: str
    @Column("full_name") own name: str ?
}
```

A nullable column is a `T ?` field. SQL `NULL` is absence in `bestie.api.db` (§5.2 there), so nothing else is needed. The text is `own`, because a `User` outlives the row it was read from; that makes `User` move-only (`core/memory.md` §4.4).

## 2. What Is Generated

The `@Table` processor (`core/metaprogramming.md` §3) emits plain functions beside the class:

```bestie
// @generated for User

const USER_COLUMNS = "id, email, full_name"

fun userFromRow(row: ptr<Row>): own User ! DbError {
    // strColumn copies the text out of the row and returns an own str
    return User.new(
        id:    try int64Column(row, "id"),
        email: try strColumn(row, "email"),
        name:  try optionalStrColumn(row, "full_name")
    )
}

fun insertUser(conn: ptr<DbConnection>, u: ptr<const User>): void ! DbError { … }
fun findUserById(conn: ptr<DbConnection>, id: int64): own User ? ! DbError { … }
```

* The object is built with `User.new`, so its rules are checked as for any other object.
* `NULL` in a column whose field is not optional is an error, not a zero.
* A field type with no column mapping, or a class without `@Id`, is a compile-time error at the annotation.

## 3. Using It

```bestie
fun activeUsers(conn: ptr<DbConnection>): own List<own User> ! DbError {
    val noArgs : array<DbValue>[0]
    val own cur = try conn.val.execute(
        "SELECT ${USER_COLUMNS} FROM users WHERE active", noArgs[..])
    defer cur.close()

    val own users = List<own User>.new()
    readUsers(cur.address(), users.address()) catch |e| {
        users.freeDeep()                    // the rows read so far
        return e
    }
    return move users
}

fun readUsers(cur: ptr<DbCursor>, users: ptr<List<own User>>): void ! DbError {
    try for (row in cur.val) {
        defer row.freeDeep()
        users.val.add(try userFromRow(row.address()))
    }
}
```

Only the constant column list is placed in the SQL text. Values are always bound as parameters (`api/db.md` §6.1).

## 4. What It Leaves Out

| ORM feature | Why it is not here |
| ----------- | ------------------ |
| Lazy relations — `user.team` runs a query | A field access that performs I/O hides its cost (`vision.md` Rule 3). Write the join, or call `findTeamById` |
| Change tracking and automatic flush | Writes happen when you call them |
| A session that caches objects | Two reads give two values. Keep your own cache where you need one |
| Hidden transactions | `begin`, `commit`, and `rollback` are already explicit, and an abandoned transaction does not compile (`api/db.md` §8) |

These rows are the reason that a mapper can be small. A package that wants a query builder or relations can be written on top of the generated functions.
