# Type Annotations

Elara is **gradually typed**: type annotations are optional and never change runtime values or coerce them. Untyped code is valid — every omitted annotation means `any` and performs no check.

Start without annotations, then add them where they document intent or catch mistakes early.

## Built-in type names

Built-in type names are `any`, `nil`, `bool`, `int`, `float`, `string`, `array`, `table`, `tuple`, `function`, `fiber`, and `userdata`.

Type names live in a type namespace separate from variables. Value bindings named `string`, `array`, `table`, or `fiber` do not conflict with the built-in type names, and built-in type names cannot be redeclared.

Type names are not runtime values: using `Point` or `Shape` alone in an expression reports `Type '<name>' cannot be used as a value`.

## Optional and tuple types

- `T?` accepts `nil` or `T`; `T??` normalizes to `T?`, and `any?` normalizes to `any`
- `(T1, T2)` is a tuple type
- `()` is the arity-0 tuple type; `(T,)` is the arity-1 tuple type; `(T)` is grouping for `T`
- `?` binds to the whole preceding type atom: `(int, string)?` is an optional tuple

```ela
let name: string? = nil
let pair: (int, string) = (1, "one")
let maybe_number: int? = 7
```

## Struct declarations

```ela
type Point = struct {
    x: int,
    y: float,
}

type Empty = struct {}
```

- A struct has zero or more uniquely named fields (at most 255)
- Field annotations are enforced on construction and on every field assignment
- Struct fields are mutable
- A duplicate type name reports `Duplicate type '<name>'`
- At most 255 fields, and field names are limited to 255 bytes

Struct values are constructed with brace syntax and can use field shorthand:

```ela
type Point = struct { x: int, y: float }

let origin = Point { x: 0, y: 0.0 }
let x = 3
let y = 4.0
let p = Point { x, y }
```

## Enum declarations

```ela
type Shape = enum {
    Circle(radius: float),
    Rect(width: float, height: float),
    None,
}
```

- An enum needs at least one variant (at most 255)
- Variant names must be unique; variant payload field names follow struct field rules
- Payload variants are constructed positionally: `Shape.Circle(1.5)`
- Unit variants are constructed by name: `Shape.None`
- The argument count must match the variant: `Variant '<V>' expects <n> fields, got <m>`

## Type aliases

```ela
type Id = int
type PointList = array
type MaybePoint = Point?
```

Aliases are transparent; annotations using an alias resolve to the aliased type. An alias cycle reports `Recursive type alias: <Name>`.

## Scoping and recursion

- All `type` declarations in a module are visible to each other and to functions regardless of declaration order
- A by-value cycle through struct fields or enum payloads reports `Recursive type by value: <Name>`
- Cycles through `array`, `table`, or `function` are allowed

```ela
type Node = struct {
    value: int,
    children: array,
}

type A = struct { b: B } // B declared later: still visible
type B = struct { a: A } // rejected: recursive type by value
```

The `Node` definition is valid because the recursion goes through `array`.

## How checking works

Elara checks annotations in two places:

| Boundary | When | Failure |
| --- | --- | --- |
| Provable mismatch in literals, calls, fields, returns | Compile time | `Type mismatch: expected <expected>, got <actual>` |
| `let`/`var` initialization and reassignment | Runtime | `Type mismatch: expected <expected>, got <actual>` |
| Function/literal/method parameters and returns | Runtime | `Type mismatch: expected <expected>, got <actual>` |
| Struct construction and field assignment | Runtime | `Type mismatch: expected <expected>, got <actual>` |
| Enum construction | Runtime | `Type mismatch: expected <expected>, got <actual>` |
| Type-annotated bindings inside patterns | Runtime | Pattern fails (see below) |

### Static checking

The compiler performs a best-effort, flow-insensitive check:

- Literal expressions have their literal types (`nil`, `bool`, `int`, `float`, `string`)
- Annotated bindings, parameters, fields, and return types use their annotations
- `let` and `var` without an annotation have static type `any` (no inference across statements)
- `const` keeps the static type of its initializer
- Calls with a known callee signature use the declared return type
- Struct construction yields that struct type; enum construction yields that enum type; tuples yield their tuple type; arrays yield `array`; table literals yield `table`
- When either side is unknown, the check is deferred to runtime
- `any` is compatible with every type in both directions

A provable mismatch fails compilation. For example:

```ela
let count: int = "not a number"
```

```text
Type mismatch: expected int, got string
```

### Runtime checks

At runtime, annotations are verified at every annotated boundary. If a value does not match, execution raises `Type mismatch: expected <expected>, got <actual>`.

A type-annotated binding **inside a pattern** behaves differently: a mismatch makes the pattern fail instead of raising a type error.

```ela
let (ok, value) = pcall(fn() {
    let Point { x: int, y } = (1, 2)
})
print(ok, value)
```

```text
false	Pattern match failed
```

A declaration-level annotation (`let x: int = value`) raises the type mismatch message, while pattern annotations fail the pattern.

## Function and method annotations

```ela
fn add(a: int, b: int) -> int {
    return a + b
}

fn double(x) = x * 2

type Vec = struct {
    x: float,
    y: float,
}

fn Vec:length_squared() -> float {
    return self.x * self.x + self.y * self.y
}
```

- Parameters and return types are optional and default to `any`
- A `= Expr` body is an implicit return checked against the return annotation
- A block body must return on every control path when the return annotation is not `nil`, `any`, or optional; otherwise compilation fails with `Function '<name>' must return '<R>'`
- Method declarations do not write `self` in the parameter list; `self` has the receiver type
- Parameter and return annotations are checked at runtime at every call

## Common mistakes

- **Expecting conversion** — `let x: float = 1` is a mismatch, not a conversion. Write `let x: float = float(1)`.
- **Expecting annotations to propagate** — an unannotated `let` has static type `any`; annotate if you want checks.
- **Returning from a partially covered branch** — a non-optional return annotation requires a return on every path.
- **Annotating a type name as a value** — types are not expressions; only constructors (`Point { ... }`, `Shape.Circle(...)`) are.
- **By-value recursion** — `type A = struct { b: B }; type B = struct { a: A }` is rejected; put one side behind `array`, `table`, or `function`.
