# Fibers

Fibers are cooperative coroutines. Each fiber has its own heap-allocated register stack and call-frame stack, and it only runs when explicitly resumed. Unlike OS threads, fibers never run in parallel and switch only at `yield` (or return/error).

Fibers are the building block for generators, pipelines, cooperative schedulers, and scripted state machines.

## Creating and resuming fibers

```ela
fn worker(initial: int) -> int {
    let received = yield(initial + 1)
    return received * 2
}

let f = fiber.create(worker)
print(fiber.status(f))
let (ok1, out1) = fiber.resume(f, 10)
print(ok1, out1, fiber.status(f))
let (ok2, out2) = fiber.resume(f, 20)
print(ok2, out2, fiber.status(f))
```

```text
suspended
true	11	suspended
true	40	dead
```

- `fiber.create(fn)` returns a `Suspended` fiber. The function must take zero or one parameter and no variadic parameter (`fiber.create expects a function`, `fiber function must take zero or one parameter`).
- `fiber.resume(f, value?)` resumes a `Suspended` fiber and returns a tuple `(bool, any)`.
- On the first resume, the fiber function starts and receives `value` if it takes one parameter.
- On later resumes, execution continues after the suspended `yield`; `yield` evaluates to the value passed to that resume (or `nil` if none).

## Sending values in and out

`yield [expr]` is an expression:

```ela
fn accumulator(start: int) {
    var total = start
    loop {
        let delta = yield(total)
        total += delta
    }
}

let acc = fiber.create(accumulator)
let (_, first) = fiber.resume(acc, 5)     // yields 5
let (_, second) = fiber.resume(acc, 3)    // yields 8
let (_, third) = fiber.resume(acc, 2)     // yields 10
print(first, second, third)
```

```text
5	8	10
```

- `yield` with no expression yields `nil`
- `yield` is only valid inside a function or method (`yield outside function`)
- `fiber.yield(value?)` is the function-call alias of the `yield` keyword

```ela
fn greeter() {
    yield("hello")
    yield("world")
    return "done"
}

let g = fiber.create(greeter)
let (ok1, first) = fiber.resume(g)
let (ok2, second) = fiber.resume(g)
let (ok3, third) = fiber.resume(g)
print(ok1, first, ok2, second, ok3, third)
```

```text
true	hello	true	world	true	done
```

## Fiber states

`fiber.status(f)` returns one of four strings:

| Status | Meaning |
| --- | --- |
| `"suspended"` | Created and never resumed, or paused at `yield` |
| `"running"` | The currently executing fiber |
| `"normal"` | Waiting for a child fiber it resumed |
| `"dead"` | Finished (returned or terminated with an error) |

Only a `suspended` fiber can be resumed. Resuming a running, normal, or dead fiber raises `Cannot resume non-suspended fiber`.

When the fiber's function returns `v`, the pending `fiber.resume` returns `(true, v)` and the fiber becomes dead. A function that falls off the end yields `nil`.

## Error propagation

An uncaught catchable error inside a child fiber does not propagate into the resumer's call stack. Instead, the child unwinds (running its defers), becomes dead, and `fiber.resume` returns `(false, error)`:

```ela
fn fails() {
    panic("boom")
}

let bad = fiber.create(fails)
let (ok, err) = fiber.resume(bad)
print(ok, err, fiber.status(bad))
```

```text
false	boom	dead
```

Non-catchable limits (`ErrGas`, `ErrOom`) propagate to the host and unwind all fibers instead of returning `(false, error)`.

## Nested fibers and pipelines

A fiber may resume another fiber. The caller becomes `normal` while its child runs and returns to `running` when the child yields or finishes. This makes staged pipelines straightforward:

```ela
fn stage_one(input: int) -> int {
    let received = yield(input + 1)
    return received * 2
}

fn stage_two(input: int) -> int {
    let received = yield(input + 2)
    return received + 3
}

let one = fiber.create(stage_one)
let two = fiber.create(stage_two)

let (_, p1) = fiber.resume(one, 1)    // 2
let (_, p2) = fiber.resume(two, p1)   // 4
let (_, final_value) = fiber.resume(two, p2) // 7
print(p1, p2, final_value)
```

```text
2	4	7
```

Fibers can be resumed from inside protected calls (`pcall`); suspension keeps the protected frame intact.

## Limits and host interaction

- Maximum call depth per fiber is 1024 and maximum register stack is 65536 slots; exceeding either raises `Fiber stack overflow`
- Calling `yield` inside a function invoked from a C native callback is rejected with `Cannot yield across C-FFI call boundary`
- When the root fiber yields under a host `elara_eval`/`elara_call`, the host receives `ELARA_YIELD` and can continue with `elara_resume`
- The CLI reports a root-level yield as `script yielded at top level` and exits with code 1

## Common mistakes

- **Resuming a dead fiber** — check `fiber.status(f)` or only resume while `suspended`.
- **Expecting `resume` to throw child errors** — always inspect the returned `(ok, value)` tuple.
- **Using `yield` at module top level** — it must be inside a function or method.
- **Yielding across a C callback** — native callbacks cannot suspend the fiber; return to script first.
- **Expecting preemption** — fibers switch only at `yield`; a tight loop without `yield` blocks the whole VM.
