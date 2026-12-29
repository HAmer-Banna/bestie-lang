# `bestie.lib.test` — Testing

Unit and integration testing for every Bestie project, run by `bestie test`.

```bestie
import bestie.lib.test
```

## Purpose and Placement

Testing lives in **lib**, not in a separate package. Every package needs tests from day one — lib and api included — and `bestie test` is part of the toolchain (`tools/package-manager.md`). A test library downloaded separately could not test the libraries it depends on. `bestie.lib.test` uses no OS facility, so it also runs in freestanding builds on a target or in an emulator. `@Timeout` and `expectPanics` are the exceptions: they need the test runner to start the program again (§5), so they are for hosted targets.

It is built with the same public mechanism any package can use: an aggregate processor (`core/metaprogramming.md` §3.2). There is no runtime discovery and no reflection.

## 1. Writing Tests

A test is a function with `@Test`. It passes if it returns, and fails if an assertion fails or it returns an error.

```bestie
import bestie.lib.test

@Test
fun parsesPort() {
    expectEq("8080".toInt() catch 0, 8080)
}

@Test("rejects a blank email")
fun rejectsBlankEmail() {
    val own repo = FakeUserRepository.new()
    defer repo.freeDeep()
    val own service = UserService.new(repo: repo.address())
    defer service.free()

    expectErr(service.create(""), UserError.InvalidEmail)
}

@Test
fun findsTheFirstUser(): void ! TestFailure {
    val own repo = sampleRepository()
    defer repo.freeDeep()

    val own u = try expectPresent(repo.find(1))    // without a user there is nothing more to check
    defer u.freeDeep()
    expectEq(u.name, "ann")
}
```

* Tests are **top-level functions**. Shared setup is an ordinary function the test calls, so each test shows everything it depends on. There is no `@BeforeEach` and no suite class whose fields carry hidden state between tests.
* A test may return `void ! E` for any error set. Returning an error fails the test and reports it, so `try` works inside tests.
* Test files are any files in the project's `tests/` directory, or functions marked `@Test` in `src/` under `when (build.test)`, which keeps them out of release builds.

## 2. Annotations

| Annotation | Target | Effect |
| ---------- | ------ | ------ |
| `@Test` / `@Test(name: str)` | function | Registers a test. The name defaults to the function name |
| `@Skip(reason: str)` | function | Registered but not run; the reason is reported |
| `@Timeout(ms: int)` | function | Fails the test if it runs longer (hosted targets) |
| `@Serial` | function | Never run concurrently with other tests (for tests that share an external resource) |

The processor checks at compile time that a `@Test` function takes no parameters and returns `void` or `void ! E`.

## 3. Assertions

| Function | Fails when |
| -------- | ---------- |
| `expect(cond: bool)` | `cond` is false |
| `expectEq(actual, expected)` | Not equal. Requires `Equable`; the report shows both values |
| `expectNe(actual, expected)` | Equal |
| `expectAbsent(x: T ?)` | `x` is present |
| `expectPresent(x: T ?): T ! TestFailure` | `x` is absent. Returns the value |
| `expectOk(x: T ! E): T ! TestFailure` | `x` is an error. Returns the value |
| `expectErr(x: T ! E, err: E)` | `x` succeeded, or failed with a different error. A value that `x` owns is freed |
| `expectPanics(f)` | Calling `f` does not panic. Runs in a process of its own, since a panic ends a process (`core/exceptions.md`); hosted targets only |
| `fail(msg: str)` | Always |

**A failed assertion records the failure, and the test goes on.** The record holds the source expression, the values, and the location. The test has failed, but the lines after it still run, so one run shows everything that is wrong. Bestie has no exceptions, so a function cannot stop its caller without the caller saying so.

**To stop at a failure, use `try`.** `expectPresent` and `expectOk` return the value to work with. Without it the test cannot continue, so they return `TestFailure` and are called with `try`, which leaves the test in the ordinary way: every `defer` runs. After any other assertion, `if (failed()) { return }` stops the test.

```bestie
errors TestFailure { Failed }

fun failed(): bool            // has an assertion of this test failed so far?
```

**Assertions belong to the thread that runs the test**, since that is how a failure finds its test. A test that starts other threads joins them and checks their results itself. Its fibers run on the same thread, so they may use assertions, and they are joined before the test returns.

There is no `assertThrows`; errors are values and are checked as values.

## 4. Test Doubles

Doubles are hand-written. A double for something that an object **stores** extends its abstract class, and one that is only passed to a function implements the protocol of the parameter (`core/memory.md` §10.1.4). There is no auto-mocking, which would need runtime instrumentation:

```bestie
class FakeUserRepository ext UserRepository {        // an abstract class with find and insert
    val own users: List<own User> = List<own User>.new()

    override fun find(id: int): own User ? {
        for (u in users) {
            if (u.id == id) { return u.deepCopy() }    // the caller owns what it gets
        }
        return
    }

    override fun insert(own u: User) {
        users.add(move u)
    }
}
```

## 5. Running

`bestie test` builds the project with `build.test` set, collects the registry the processor generated for each module, and runs it.

* Tests run in parallel across threads, except `@Serial` ones.
* **A panic does not hide the other tests.** It ends the test program, as everywhere. `bestie test` started that program and watches it, so it reports the test that panicked, and starts the program again for the tests that have not finished. A test that exceeds its `@Timeout` is handled in the same way.
* `bestie test <pattern>` runs the tests whose names match.
* Output is human-readable by default; `--format junit` writes JUnit XML for CI.
* The exit code is non-zero when any test fails.

## 6. Non-Goals

* No suite classes, fixtures with hidden state, or global ordering
* No exception assertions — errors are values
* No runtime mocking or instrumentation
* No implicit network or filesystem access
