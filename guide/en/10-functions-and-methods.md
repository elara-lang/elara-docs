# Functions and Methods

Functions are values: you can store them in variables, pass them to other functions, and return them. Elara supports named declarations, anonymous literals, closures, methods on structs and enums, variadic parameters, spread arguments, and tail-call optimization.

## Declarations and literals

A named function uses `fn name(params) -> ReturnType Body`:

```ela
fn add(a: int, b: int) -> int {
    return a + b
}

fn double(x) = x * 2

let square = fn(x) = x * x

print(add(2, 3), double(4), square(5))
```

```text
5	8	25
```

- A named declaration binds `name` immutably
- At module level, function declarations are hoisted and visible in every function body, so mutual recursion works
- In a block, a named function is visible inside its own body and after its declaration
- `-> Type` is optional and defaults to `any`
- A `= Expr` body is an implicit return
- Parameters are immutable and must have unique names (`Duplicate parameter '<name>'`)
- Anonymous functions have no self-recursion name

## Calls and evaluation order

- The callee is evaluated first, then arguments left to right
- Statement-position calls discard their result; expression-position calls yield a single value
- Calling a non-function value reports `Attempt to call a non-function value (<type>)`
- Arity is strict: a fixed function must receive exactly its parameter count (`Wrong number of arguments: expected <n>, got <m>`)
- A variadic function must receive at least its fixed parameter count (`Wrong number of arguments: expected at least <n>, got <m>`)
- Parameter and return annotations are checked at runtime

```ela
let args = [1, 2]
let total = add(...args)
print(total)
```

```text
3
```

## Closures and upvalues

A closure captures every enclosing function local, parameter, and `self` that it references. Captured bindings live in shared upvalue cells:

```ela
fn make_adder(base: int) -> any {
    return fn(offset: int) { return base + offset }
}

let add_five = make_adder(5)
print(add_five(7))
```

```text
12
```

- Capture is by reference and shared: two closures capturing the same variable see each other's mutations
- Captured values stay valid after the enclosing block exits
- Loop variables and per-iteration `let`/`var` bindings are fresh cells per iteration:

```ela
fn make_capturers() {
    let fns = []
    for value in [1, 2, 3] {
        fns[#fns] = fn() { return value }
    }
    return fns
}

let fns = make_capturers()
print(fns[0](), fns[1](), fns[2]())
```

```text
1	2	3
```

- `const` values are folded at compile time and never captured
- Functions compare by identity

## Methods and `self`

Declare a method with `fn Type:name(...)`:

```ela
type Point = struct {
    x: int,
    y: int,
}

fn Point:sum() -> int {
    return self.x + self.y
}

let p = Point { x: 3, y: 4 }
print(p:sum())
```

```text
7
```

- `Type` must be a struct or enum declared in the same module
- The method has an implicit immutable first parameter `self: Type`
- Methods live in the type's method table and travel with the type
- A duplicate method reports `Duplicate method '<name>' on type '<Type>'`
- Method declarations may appear anywhere at module top level, in any order relative to the type
- `obj:name(args)` evaluates `obj` once and calls the method with `obj` as `self`
- Missing methods report `Unknown method '<name>' on type '<Type>'`

Method lookup for different receivers:

| Receiver | Resolution |
| --- | --- |
| `struct`, `enum` | Look up `name` in the type's method table |
| `table` | Look up `name` as a field (and through `__index`); the value must be callable |
| `array` | Resolve to the matching `array` module function (`push`, `pop`, `sort`, ...) |
| Other types | `Attempt to call method '<name>' on <type>` |

- `obj.field` accesses struct fields only and does not expose methods
- `self` outside a method reports `self is only valid inside a method`
- Assigning to `self` reports `Cannot assign to 'self'`
- Methods are not first-class values; `:` always requires a call

## Variadics, spread, and tuples

A variadic parameter `...rest` collects extra arguments into a fresh array:

```ela
fn sum_all(first: int, ...rest) -> int {
    var total = first
    for value in rest {
        total += value
    }
    return total
}

print(sum_all(1, 2, 3, 4))
```

```text
10
```

- `...rest` must be the last parameter and requires a name (`Variadic parameter requires a name`)
- `rest` is a fresh array, possibly empty
- The only valid annotation for `rest` is `array`
- Spread in calls: `f(a, ...values)` expands an array at the spread position
- Spread in array literals: `[0, ...values, 9]`
- The spread expression must be an array (`Spread value must be an array`); tuples are not spreadable

Tuples carry multiple values:

```ela
let pair = (1, "two")
let (number, text) = pair
print(number, text)
```

```text
1	two
```

- `(a, b)` constructs a 2-tuple; larger arities work the same way
- `(a)` is grouping; `(a,)` is a 1-tuple
- Tuples are immutable and compare structurally

## Tail calls

`return f(args)` is compiled as a tail call when the enclosing function contains **no** `defer` statement. Tail calls reuse the current call frame in constant stack space, so deep recursion works:

```ela
fn countdown(n: int, acc: int) -> int {
    if n == 0 {
        return acc
    }
    return countdown(n - 1, acc + 1)
}

print(countdown(1000000, 0))
```

```text
1000000
```

- Only direct `return <call>` forms are tail-call optimized
- Calls in other expressions are never optimized
- `return self:method(args)` is optimized under the same rules
- A `defer` anywhere in the function disables tail calls for that function
- The omitted frames may be summarized in stack traces (`omitted_tail_calls`)

## Common mistakes

- **Calling with the wrong number of arguments** — arity is strict; use a variadic parameter or pass a default explicitly.
- **Expecting a method to be stored as a field** — methods belong to the type; `obj.field` only reads fields.
- **Writing `fn(x) { return x }` as an expression body** — `fn(x) = x` is the concise form; a `{ ... }` body needs an explicit `return`.
- **Mutating a captured variable from two closures and expecting copies** — captures share one cell by design.
- **Relying on tail calls in a function with `defer`** — `defer` disables tail-call optimization.
