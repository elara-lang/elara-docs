# Defer and Resource Cleanup

`defer` schedules cleanup code to run when the current block scope exits. It is Elara's deterministic alternative to `try`/`finally`: registration happens at the `defer` statement, and execution happens later in strict LIFO order on every exit path.

## `defer` blocks

`defer { ... }` registers a hidden zero-argument closure in the current scope:

```ela
fn work() {
    defer { print("cleanup") }
    print("body")
}
work()
```

```text
body
cleanup
```

The block captures enclosing locals like any closure, so it can use variables created earlier in the function. The hidden closure is not callable by the script.

## `defer let` and `defer var` with `__close`

`defer let name = expr` and `defer var name = expr` register **close bindings**. On scope exit, each non-`nil`, non-`false` value must implement `__close(self, err)`:

- For a table, `__close` is looked up in its metatable
- For a struct or enum, `__close` is looked up as a method on the type
- `nil` and `false` are ignored silently
- Any other value raises `Variable marked with 'defer' has no '__close' metamethod`

```ela
fn make_resource(name) {
    let resource = { name: name }
    table.set_metatable(resource, {
        __close: fn(target, err) { print("closing " + target.name) },
    })
    return resource
}

fn use_resources() {
    defer { print("cleanup block") }
    defer let first = make_resource("first")
    defer let second = make_resource("second")
    print("using resources")
}

use_resources()
```

```text
using resources
closing second
closing first
cleanup block
```

Registration happens after the initializer is evaluated and matched; if evaluation raises, no defer entry is registered. `defer const` is a syntax error (`defer requires let or var binding`).

## LIFO order and exit paths

Each entry registered in a scope runs exactly once, in reverse registration order, when that scope exits:

- normal end of block `}`
- `return`
- `break` and `continue` (all scopes between the jump and the loop)
- error unwinding
- fiber termination

Scopes exit from innermost to outermost, so inner defers run before outer defers. `defer` statements directly in a loop body register a new entry per iteration, and each iteration's entry runs when that iteration's block exits.

```ela
fn early() {
    defer { print("cleanup") }
    return "returned"
}

print(early())
```

```text
cleanup
returned
```

## The `err` argument

A close hook receives `(self, err)`:

- On a normal exit, `err` is `nil`
- During error unwinding, `err` is the error value being propagated: the message string for VM errors, or the payload passed to `panic(value)`

```ela
fn failing() {
    defer {
        print("cleanup on error")
    }
    panic("boom")
}

let (ok, err) = pcall(failing)
print(ok, err)
```

```text
cleanup on error
false	boom
```

## Errors raised by hooks

- If a hook raises during a **normal** exit, the error starts propagating and remaining defers still run in LIFO order
- If a later hook raises too, the later error replaces the earlier one while all hooks still execute
- If a hook raises during an **error unwind**, its error replaces the in-flight error and unwinding continues
- `ErrGas` and `ErrOom` are non-catchable; they skip remaining defer hooks so sandboxed execution terminates deterministically

## Tail-call interaction

A function containing **any** `defer` statement is not tail-call optimized. `return f(...)` compiles to a normal call followed by cleanup instead of reusing the frame.

This conservative rule guarantees pending defers always run. If you need tail calls in a recursive function, keep `defer` out of it.

## Common mistakes

- **Expecting a `defer let` value without `__close` to be ignored** — only `nil` and `false` are ignored; every other value needs a callable `__close`.
- **Using `defer const`** — only `let` and `var` are allowed.
- **Assuming defer runs immediately** — it runs when the scope exits, not at the statement.
- **Relying on LIFO order being reversed** — entries run last-registered first; register cleanup in the opposite order of acquisition.
- **Expecting tail calls inside a function with `defer`** — the compiler disables them.
