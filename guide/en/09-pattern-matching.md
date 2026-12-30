# Pattern Matching

Patterns inspect a value, test its shape, and bind names. They appear in `match` expressions, `let`/`var` declarations, and `for` loops. Patterns have no side effects: only guards may call functions.

## Pattern kinds

### Wildcards and bindings

- `_` matches any value and binds nothing
- `name` matches any value and binds it to `name`
- `name: Type` matches only when the value satisfies `Type`

```ela
match value {
    n: int => "an int",
    s: string => "a string",
    _ => "anything else",
}
```

A type mismatch inside a pattern is a **pattern failure**, not an error: `match` tries the next arm, `for` moves to the next iteration, and `let`/`var` raises `Pattern match failed`.

### Literal patterns

`nil`, `true`, `false`, integers, floats, strings, and negated numeric literals are valid patterns:

```ela
let kind = match n {
    0 => "zero",
    -1 => "minus one",
    true => "true",
    nil => "nil",
    _ => "other",
}
```

Literal matching uses value equality, including numeric unification: `1` matches `1.0`, `-0.0` matches `0`, and `NaN` never matches. Interpolation is not allowed in patterns (`Interpolation is not allowed in patterns`).

### Tuple patterns

- `(p1, p2)` matches a tuple of the same arity
- `(p)` is a grouping pattern
- `(p,)` matches a 1-tuple

```ela
let (status, payload) = (true, 42)
```

### Array patterns

```ela
match items {
    [] => "empty",
    [only] => "one element",
    [head, ..tail] => "head with tail",
    [..] => "any array",
    _ => "not an array",
}
```

- Matches only arrays
- Without `..`, the length must match exactly
- `..rest` binds a **new array copy** of the remaining elements
- `..` ignores the remaining elements
- `[..]` matches any array; `[]` matches only an empty array

### Struct patterns

```ela
match point {
    Point { x, y } => "x = {x}, y = {y}",
    _ => "other",
}
```

- Matches only values of the exact named struct type
- `f` is shorthand for `f: f`
- Without `..`, every field of the struct must be listed
- With `..`, unlisted fields are ignored
- Unknown fields report `Unknown field '<field>' for type '<Type>'`

### Enum patterns

```ela
match shape {
    Shape.Circle(radius) => "circle {radius}",
    Shape.Rect { width, height } => "rect {width}x{height}",
    Shape.None => "none",
}
```

- Unit variants have no payload and use `TypeName.Variant`
- Positional patterns must list exactly the variant's payload fields
- Named patterns follow the struct pattern rules, including `..`

### Alternative patterns

`p1 | p2 | ...` tries alternatives left to right; the first match wins.

```ela
let label = match n {
    0 | 1 => "small",
    -1 | -2 => "negative small",
    _ => "other",
}
```

All alternatives must bind the same set of names; otherwise compilation fails with `Alternative patterns must bind the same names`.

## `match` expressions

```ela
type Shape = enum {
    Circle(radius: float),
    Rect(width: float, height: float),
    None,
}

let area = match shape {
    Shape.Circle(r) if r >= 0.0 => 3.141592653589793 * r * r,
    Shape.Rect(w, h) => w * h,
    Shape.None => 0.0,
    _ => 0.0,
}
```

How `match` evaluates:

1. The scrutinee is evaluated exactly once
2. Arms are tested in source order
3. A failing pattern tries the next arm and leaves no bindings behind
4. If the pattern succeeds and the arm has a guard (`if Expr`), the guard runs with the arm's bindings in scope; a falsy guard tries the next arm
5. A matching arm evaluates its body: an expression arm yields the expression value; a block arm yields its block value
6. Arm bindings are scoped to that arm's guard and body
7. If no arm matches, runtime raises `Non-exhaustive match`

Exhaustiveness is **not** checked at compile time, so include a fallback `_` arm when a match might not cover every value. A match must have at least one arm (`match requires at least one arm`).

A map literal arm must be parenthesized (`=> ({ k: 1 })`) because `=> {` always starts a block arm.

## Patterns in declarations and loops

```ela
let (ok, value) = result
var [first, ..rest] = numbers
for Point { x, y } in points {
    // ...
}
```

- In `let`/`var`, a failed pattern reports `Pattern match failed`
- In `for`, a failed pattern reports `Pattern match failed` for that iteration
- Loop patterns bind fresh immutable values per iteration
- Range loops require a plain identifier as the loop variable (`Range loop variable must be an identifier`)
- Alternative patterns are allowed in `let`/`var`/`for` when they bind identical names

## Failure behavior

Bindings from a failed pattern never escape and do not modify outer bindings. A pattern either succeeds and binds its names atomically, or fails. Only guard expressions can produce observable side effects, and a falsy guard discards the pattern bindings.

## Common mistakes

- **Forgetting the fallback arm** — without `_` or a complete set of variants, an unmatched value raises `Non-exhaustive match`.
- **Checking a struct pattern without `..`** — every field must be listed when `..` is omitted.
- **Expecting `..rest` to share storage** — `..rest` creates a new array copy of the tail.
- **Using interpolated strings as patterns** — patterns cannot interpolate; use an exact string literal.
- **Alternative patterns with different names** — every branch must bind the same names.
