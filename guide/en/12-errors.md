# Errors and pcall

Runtime failures in Elara are values. A script can throw any value with `panic`, catch failures with `pcall`, and inspect error messages and stack traces at the host boundary.

## Raising errors: `panic` and `assert`

- `panic(value)` raises an error carrying `value` unmodified. The value can be a string, a table, a number — anything.
- `assert(cond, msg?)` returns `cond` when it is truthy. When it is falsy, it raises `msg` if provided, or the string `"Assertion failed"`.

```ela
let (ok, payload) = pcall(fn() { panic({ code: 42, reason: "non-string" }) })
print(ok, payload.code, payload.reason)

let (checked, message) = pcall(assert, false, "assert failed")
print(checked, message)

let value = assert(5)
print(value)
```

```text
false	42	non-string
false	assert failed
5
```

Arity errors: `panic expects 1 argument`, `assert expects 1 or 2 arguments`.

VM-generated errors (bad arithmetic, indexing errors, failed patterns, module errors, and so on) carry an interned message string as their payload.

## Catching errors with `pcall`

`pcall(fn, args...)` is a **special form** recognized by the compiler — it is not a first-class value and cannot be stored or passed around (`pcall is a compiler intrinsic and cannot be used as a value`).

It returns a 2-tuple `(bool, any)`:

- `(true, result)` when the call returns normally
- `(false, error)` when the call raises a catchable error

`pcall(f)` calls `f()` with no extra arguments; `pcall(f, a, b)` calls `f(a, b)`. Calling `pcall` with zero arguments raises `pcall expects at least 1 argument`.

```ela
fn divide(a, b) {
    if b == 0 {
        panic("division by zero")
    }
    return a / b
}

let (ok, result) = pcall(divide, 10, 2)
print(ok, result)

let (failed, err) = pcall(divide, 10, 0)
print(failed, err)
```

```text
true	5
false	division by zero
```

`pcall` catches `ErrRuntime`, `ErrModule`, `ErrSyntax`, `ErrVerify`, and `ErrType` — including errors raised by `panic`. The error payload is the panic value for `panic(v)`, or the message string for VM/module/compile errors.

If the function returns a tuple, the success tuple preserves it: `(true, (a, b))`.

## Non-catchable limits

`ErrGas` (instruction gas exhausted) and `ErrOom` (memory ceiling reached) are **not** catchable by `pcall`. A script cannot trap termination in `while true { pcall(...) }`.

These limit errors unwind all frames to the host boundary, skip defer hooks so termination is deterministic, and close open upvalues. The state remains usable afterwards.

## Error handling patterns

### Return a value or an error

```ela
fn parse_positive(text) {
    let number = tonumber(text)
    if number == nil {
        return (nil, "not a number")
    }
    if number <= 0 {
        return (nil, "must be positive")
    }
    return (number, nil)
}

let (value, err) = parse_positive("42")
print(value, err)
```

```text
42	nil
```

### Cleanup on failure

Use `defer` to register cleanup and `pcall` to catch failures:

```ela
fn process() {
    defer { print("closing file") }
    panic("read failed")
}

let (ok, err) = pcall(process)
print(ok, err)
```

```text
closing file
false	read failed
```

### Catching errors from modules

`import` failures and compile errors inside imported modules are catchable; for example, a dynamic import of a missing module can be wrapped in `pcall` to fall back to defaults.

## Stack traces and CLI diagnostics

When an error reaches the host, the VM records up to 64 trace entries with source name, function name, line number, program counter, and whether the frame is native. Tail calls record how many frames were omitted (`omitted_tail_calls`).

The `elara` CLI prints diagnostics to stderr in the form:

```text
source.ela:line:column: message
  at function (source.ela:line)
  at <anonymous> (source.ela:line)
```

Compile errors use `source.ela:line:column: message`; usage errors print `elara: message` plus usage; exit code is `1` for compile/runtime/verify/module/type errors and `2` for usage or I/O errors. Stripped bytecode has line 0, reported as `0:0`.

At the C API level, inspect failures with `elara_last_error`, `elara_last_status`, and `elara_get_trace` (see [Embedding Elara in C and C++](19-embedding.md)).

## Fibers and errors

An uncaught catchable error inside a child fiber does not crash the resumer: `fiber.resume` returns `(false, error)`. Non-catchable limits propagate to the host instead. See [Fibers](13-fibers.md).

## Common mistakes

- **Ignoring the boolean returned by `pcall`** — always destructure `(ok, value)` and check `ok` before using the second element.
- **Storing `pcall` in a variable** — it is a compiler intrinsic, not a value; use a wrapper function if you need to pass the behavior around.
- **Trying to catch gas or out-of-memory errors** — these limits always terminate to the host.
- **Assuming errors carry only strings** — `panic` can throw any value; check the payload type before using it as a string.
- **Using `assert` to validate user input in production** — `panic`/`assert` abort the current protected call; prefer returning an `(ok, value)` tuple for expected failures.
