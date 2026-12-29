# Example: Dependency Injection

> **An example, not part of Bestie.** It shows how to build this with public features; see the [index](../README.md).

Dependency injection means that a class receives what it needs instead of creating it. In Bestie that needs no framework: dependencies are fields, and `new` fills them.

## 1. By Hand

```bestie
abstract class UserRepository {
    abstract fun find(id: int): own User ?
}

class SqlUserRepository ext UserRepository {
    val ref db: PgConnection                 // the class of the database driver
    override fun find(id: int): own User ? { … }
}

class Mailer {
    val ref config: SmtpConfig
}

class UserService {
    val ref users:  UserRepository
    val ref mailer: Mailer
}

fun main() {
    val own db = postgres.connect(databaseUrl()) catch |e| panic(e.toStr())
    defer db.close()
    val own smtp = SmtpConfig.new(host: "mail.example.com", port: 587)
    defer smtp.freeDeep()

    val own users = SqlUserRepository.new(db: db.address())
    defer users.freeDeep()
    val own mailer = Mailer.new(config: smtp.address())
    defer mailer.freeDeep()
    val own service = UserService.new(users: users.address(), mailer: mailer.address())
    defer service.freeDeep()

    …
}
```

* `main` **owns** the objects, and the classes refer to them with `ref`. It is visible who frees what: `.address()` in a call lends an object, and `move` would give it away (`core/memory.md` §6).
* **Write the `defer` right after the object.** They run in reverse order, so nothing is freed while something still refers to it. Leaving one out is a compile-time error.
* `smtp`, `users`, `mailer`, and `service` live and die in `main`, so the compiler puts them on the stack as far as they fit (`core/memory.md` §12.1).
* A dependency that can be replaced is an **abstract class**, because a protocol cannot be the type of a field ([Functions and classes](../functions-and-classes.md)). One that is never replaced is just its class, like `Mailer` here.
* Order is checked: a dependency must exist before it is used.
* A test builds `UserService` with a `FakeUserRepository`, and needs nothing else.

**Start here, and stay here while `main` is readable.** Twenty lines of wiring that anyone can follow are better than a container that hides them.

## 2. A Generated Container

When the wiring is long and mechanical, a processor (`core/metaprogramming.md` §3.2) can write it. Two annotations are enough:

```bestie
annotation Component(provides: str = "")     // the abstract class this class stands for, if any

@Component(provides = "UserRepository")
class SqlUserRepository ext UserRepository {
    val ref db: PgConnection
    …
}

@Component
class Mailer {
    val ref config: SmtpConfig
}

@Component
class UserService {
    val ref users:  UserRepository
    val ref mailer: Mailer
}
```

An aggregate processor reads every `@Component` class in the module. Each `ref` field is a dependency. The processor sorts the classes so that dependencies come first, and emits one ordinary class:

```bestie
// @generated — shown by `bestie expand`

class Components {
    val own users:   SqlUserRepository
    val own mailer:  Mailer
    val own service: UserService

    init(db: ptr<PgConnection>, config: ptr<SmtpConfig>) {
        this.users   = SqlUserRepository.new(db: db)
        this.mailer  = Mailer.new(config: config)
        this.service = UserService.new(users: this.users.address(), mailer: this.mailer.address())
    }
}
```

```bestie
val own app = Components.new(db: db.address(), config: smtp.address())
defer app.freeDeep()                    // frees in reverse order: service first
```

**The whole container is one object.** It creates its components itself and never replaces them, so they lie inside it (`core/memory-layout.md` §5.1). Three components cost no allocation of their own, and `app` itself can be on the stack of `main`.

**What no component provides becomes a parameter.** `PgConnection` and `SmtpConfig` are not components, so the container asks for them, and forgetting one is an ordinary compile-time error in `main`.

The processor reports, at the user's annotation:

* two components that provide the same abstract class
* a cycle, with the path: `A → B → A`
* a `provides` name that no field uses

## 3. What Changes from Spring

| Spring | Here |
| ------ | ---- |
| Scans the classpath at startup | Reads one module's declarations at compile time; another module is listed explicitly |
| Creates objects by reflection | Calls `new` |
| A missing bean fails when the program starts | A missing dependency does not compile |
| `@Singleton`, `@Scoped`, `@Transient` | One object per container. An object per request is a local variable in the handler |
| `container.get(UserService)` | `app.service` — a field |

There is no lookup by type or by name at run time, so the container cannot become a hidden global.
