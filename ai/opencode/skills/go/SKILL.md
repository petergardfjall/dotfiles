---
name: Go Development
description:
  Design, implement, test, and refactor idiomatic Go code emphasizing
  modularity, readability, testability, and standard-library-first engineering
---

# Go Development Guidelines

Before writing code, inspect `go.mod` to check the project's Go version and
existing dependencies, and follow established conventions in surrounding
packages.

## 1. Modularity (High Cohesion, Low Coupling)

- **Organize packages by domain/responsibility, not layer.** Avoid generic
  grab-bag packages (`utils`, `helpers`, `common`, `models`). Each package
  should have a single, clear purpose and a minimal exported API.
- **Keep dependencies directional and explicit.** Inject dependencies via
  constructors (`NewService(store, clock)`) or function parameters. Avoid
  mutable package-level globals and `init()` side effects.
- **Accept interfaces, return concrete types.** Define narrow interfaces
  (typically 1–3 methods) on the _consumer_ side, and only introduce an
  interface when there are multiple implementations or a real testing seam.
- **Separate pure logic from I/O.** Isolate business rules, parsing, validation,
  and state transitions from transport (HTTP/gRPC/CLI) and storage layers so
  core logic has zero external coupling.
- **Prefer composition over inheritance-like hierarchies.** Use struct embedding
  sparingly—only when forwarding behavior intentionally, not merely to reuse
  fields.

## 2. Readability

- **Keep the happy path left-aligned.** Use guard clauses and early returns;
  avoid `else` blocks after a `return`, `continue`, or `break`.
- **Write small, single-purpose functions.** Each function should operate at one
  level of abstraction and read cleanly top-to-bottom. Extract helpers when a
  block has a distinct responsibility or deep nesting.
- **Use idiomatic Go naming.**
  - Short names in narrow scopes (`i`, `r`, `w`, `ctx`, `err`); descriptive
    names for package-level symbols and wider scopes.
  - Avoid package-name stuttering (`user.Service`, not `user.UserService`).
  - Name single-method interfaces with `-er` where natural (`Reader`,
    `TokenVerifier`).
- **Make the zero value useful** when practical, and validate invariants in
  constructors when a zero value is invalid.
- **Handle errors explicitly and add context at boundaries.**
  - Wrap errors with `%w` when callers need to inspect them
    (`fmt.Errorf("load user %s: %w", id, err)`), and inspect with `errors.Is` /
    `errors.As`.
  - Don't both log and return the same error; handle it once at the appropriate
    boundary.
- **Keep concurrency obvious.** Pass `context.Context` as the first parameter
  (never store it in a struct). Every goroutine must have a clear owner,
  cancellation path, and shutdown guarantee (avoid fire-and-forget goroutines).

## 3. Standard Library First

Before writing custom helpers or adding a third-party dependency, check whether
the Go standard library (for the version in `go.mod`) already provides it:

- **Collections & comparisons:** `slices`, `maps`, `cmp` (`cmp.Or`), `iter`,
  built-in `min`, `max`, `clear`.
- **Errors:** `errors.Is`, `errors.As`, `errors.Join`, `fmt.Errorf` with `%w`.
- **Logging:** `log/slog`.
- **HTTP:** `net/http` (including method + path patterns in `http.ServeMux`,
  `http.MaxBytesReader`, standard middleware `func(http.Handler) http.Handler`).
- **I/O & filesystems:** `io`, `io/fs`, `bufio`, `bytes`, `strings`, `embed`,
  `os.Root` (Go 1.24+ for traversal-safe directory access).
- **Concurrency:** `context` (`WithTimeoutCause`, `AfterFunc`, `WithoutCancel`),
  `sync` (`OnceFunc`, `OnceValue`, `WaitGroup.Go` on Go 1.25+), typed atomics
  (`sync/atomic.Bool`, `atomic.Pointer[T]`).
- **Networking, time, randomness, CLI:** `net/netip`, `time`, `math/rand/v2`,
  `crypto/rand`, `flag`, `encoding/json`.
- **Testing:** `testing`, `net/http/httptest`, `testing/fstest`,
  `testing/iotest` (and `testing/synctest` on Go 1.25+).

Only introduce an external dependency when the standard library genuinely falls
short (e.g., database drivers, complex protocol clients) and the trade-off is
clear.

## 4. Testability & Testing Practices

- **Design for deterministic unit tests.** Keep core logic pure. Inject time
  (`func() time.Time`), randomness, filesystems (`fs.FS`), and external clients
  at package boundaries rather than calling globals directly.
- **Prefer table-driven tests** with `t.Run` subtests for functions with
  multiple inputs or edge cases.
- **Test observable behavior through public APIs.** Use external test packages
  (`package foo_test`) when verifying exported contracts; use internal tests
  only when testing unexported invariants directly.
- **Prefer simple fakes/stubs over mocking frameworks.** Because interfaces are
  small and consumer-defined, a 10-line in-memory fake or function field is
  usually clearer and less brittle than generated mocks.
- **Use standard testing helpers:** `t.Helper()`, `t.TempDir()`,
  `t.Cleanup(...)`, `t.Parallel()` (where safe), and `t.Context()` (Go 1.24+).
- **Test functions at the top**. Place helper functions below the test
  functions.

## 5. Verification Checklist

Before considering a Go change complete:

1. Format and vet: `gofmt -l .` (or project formatter) and `go vet ./...`.
2. Run tests with the race detector: `go test -race ./...`.
3. Review the diff for:
   - Unnecessary abstractions or overly wide interfaces
   - Reinvented stdlib functionality or avoidable new dependencies
   - Deep nesting, overly long functions, or unclear error context
   - Unbounded goroutines or ignored cancellation (`ctx.Done()`)
