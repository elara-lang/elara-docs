# Values and Types

Every Elara value has a runtime type. Type annotations are optional, so you can write small scripts without them and add types later where they help.

## Runtime types

| Runtime type | `type(v)` | Examples |
| --- | --- | --- |
| nil | `"nil"` | `nil` |
| bool | `"bool"` | `true`, `false` |
| int | `"int"` | `42`, `-7` |
| float | `"float"` | `3.5`, `1e-9` |
| string | `"string"` | `"hello"` |
| array | `"array"` | `[1, 2, 3]` |
| table | `"table"` | `{ name: "Elara" }` |
| tuple | `"tuple"` | `(1, "two")` |
| struct | user type name | `Point { x: 1, y: 2 }` |
| enum | user type name | `Shape.Circle(1.5)` |
| function | `"function"` | `fn(x) = x` |
| fiber | `"fiber"` | `fiber.create(fn)` |
| userdata | `"userdata"` | host-defined payload |

```ela
print(type(1), type(1.5), type("x"), type([1]), type((1, 2)))
```

```text
int	float	string	array	tuple
```

## Truthiness

Only `nil` and `false` are falsy. Everything else is truthy — including `0`, `0.0`, `""`, `[]`, `{}`, and empty strings.

```ela
print(not nil, not false, not 0, not "")
```

```text
true	true	false	false
```

Conditions in `if`, `while`, and `for` use this rule, as do the logical operators. The prelude function `bool(v)` converts any value with the same rule.

## Numbers and arithmetic

Elara has two distinct numeric types:

- `int` is a signed 64-bit integer. Small values are stored inline; larger ones are boxed transparently.
- `float` is an IEEE-754 binary64 value.

There is no implicit conversion between the two types, and no implicit conversion from strings. Mixing `int` and `float` in arithmetic promotes the `int` to `float`.

| Operation | Result |
| --- | --- |
| `+`, `-`, `*` on two `int` values | wrapping two's-complement `int` (never traps) |
| `+`, `-`, `*`, `/` with a `float` | `float` |
| `/` | always `float`, even for `int / int` |
| `%` | remainder with the sign of the dividend; `% 0` raises `Modulo by zero` |
| `**` | `float` power |
| `&`, `\|`, `^`, `~`, `<<`, `>>` | 64-bit bitwise operations on `int`; shift counts are masked with `& 63` |
| unary `-` | negate (wrapping for `int`) |

```ela
print(1 + 2, 1 / 2, 7 % 3, 2 ** 10)
print(1 & 3, 1 | 2, 5 ^ 1, 1 << 4, 16 >> 2, ~0)
```

```text
3	0.5	1	1024
1	3	4	16	4	-1
```

`+` on two strings concatenates them; every other non-matching operator pair raises an error such as `Attempt to perform '-' on string and string` unless a metamethod handles it.

### `NaN` and comparisons

- Numeric comparisons with `NaN` are `false`, except `!=` which is `true`
- `NaN == NaN` is `false`
- `-0.0 == 0.0` is `true`
- Comparing numbers of different types works numerically: `1 == 1.0` is `true`

## Strings

Strings are immutable byte sequences, UTF-8 by convention. They are not mutated by any operation; functions return new strings.

- `#s` returns the byte length in O(1)
- `+` concatenates two strings
- `s[i]` reads the byte at 0-based index `i` as a one-byte string
- A negative read index `-k` normalizes to `len - k`
- An out-of-range read returns `nil`
- Writing `s[i] = v` raises `Cannot modify string`
- Comparison is lexicographic by UTF-8 bytes

```ela
print("ab" + "cd", #"hello", "abc"[0], "abc"[-1], "abc"[3])
```

```text
abcd	5	a	c	nil
```

String helpers such as `string.slice`, `string.find`, and `string.split` live in the `string` module, covered in [Prelude and Standard Library](16-prelude-and-stdlib.md).

## Tuples

Tuples are immutable, fixed-length sequences and first-class values:

```ela
let pair = (1, "two")
let one = (42,)
let triple = (1, 2, 3)
```

- `(expr)` is ordinary grouping
- `(expr,)` is a 1-tuple
- `(a, b)` is a 2-tuple
- Tuples compare structurally: `(1, 2) == (1, 2)` is `true`

Tuples are useful for returning multiple values and for destructuring:

```ela
let (status, value) = (true, 42)
print(status, value)
```

```text
true	42
```

## Structs and enums

Structs and enums are declared with `type` and are nominal: two different user types are never the same type even when their fields match.

```ela
type Point = struct {
    x: int,
    y: int,
}

type Shape = enum {
    Circle(radius: float),
    Rect(width: float, height: float),
    None,
}

let p = Point { x: 1, y: 2 }
let c = Shape.Circle(1.5)
let n = Shape.None
```

- Struct fields are mutable and accessed with `obj.field`
- Struct literals support field shorthand: `Point { x, y }` means `Point { x: x, y: y }`
- Enum payload variants are constructed positionally: `Shape.Circle(1.5)`
- Unit variants have no payload: `Shape.None`
- Structs compare structurally when they have the same type and equal fields
- Enums compare structurally when they have the same type, variant, and payload

Declarations, annotations, and checking are covered in [Type Annotations](07-type-annotations.md).

## Functions

Functions are first-class values. Two functions are equal only when they are the same function. Function declarations, closures, and methods are covered in [Functions and Methods](10-functions-and-methods.md).

## Equality and comparison

- Numbers compare numerically across `int` and `float` (`1 == 1.0`)
- Strings compare by bytes
- Tuples, structs, and enums compare structurally
- Arrays, tables, functions, fibers, and userdata compare by identity by default
- `NaN` is never equal to anything, including itself
- `!=` is always the negation of `==`
- Booleans compare with `false < true`

```ela
print(1 == 1.0, -0.0 == 0.0)
print([1, 2] == [1, 2], (1, 2) == (1, 2), (1, 2) == (1, 3))
```

```text
true	true
false	true	false
```

Note that two separately created arrays with the same elements are **not** equal — arrays use identity equality. The same applies to tables unless a metatable overrides `__eq`.

## Logical operators and shorthands

`and` and `or` short-circuit and return one of their operands, not a boolean:

```ela
print(0 or 7, true and "ok", false and "never", nil or "fallback")
```

```text
0	ok	false	fallback
```

- `not v` returns a boolean
- `a ?? b` returns `a` when `a` is not `nil`, otherwise `b`
- `cond ? a : b` returns `a` when `cond` is truthy, otherwise `b`; only the chosen branch is evaluated

```ela
print(nil ?? "default", 0 ?? "default", false ? "yes" : "no")
```

```text
default	0	no
```

These operators are right-associative where expected: `a ? b : c ? d : e` parses as `a ? b : (c ? d : e)`.
