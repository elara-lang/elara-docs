# Prelude and Standard Library

Every module starts with a small prelude: a set of bindings available without `import`. The standard library modules are also auto-bound as prelude values, so `math.abs(-3)` works out of the box in every module.

## Prelude bindings

| Name | Signature | Behavior |
| --- | --- | --- |
| `print` | `(...any) -> nil` | Writes `tostring` of each argument separated by `\t` plus `\n` to stdout; requires `ELARA_CAP_STDIO` |
| `type` | `(any) -> string` | Returns the runtime type name (`"int"`, `"string"`, `"array"`, user struct/enum name, ...) |
| `tostring` | `(any) -> string` | Converts to string, using `__tostring` when present |
| `tonumber` | `(any, base?) -> int\|float\|nil` | Parses strings or converts numbers; returns `nil` on failure |
| `int` | `(any) -> int` | Strict conversion to `int`; raises on failure |
| `float` | `(any) -> float` | Strict conversion to `float`; raises on failure |
| `bool` | `(any) -> bool` | Truthiness conversion (`false` only for `nil`/`false`) |
| `assert` | `(any, any?) -> any` | Returns the value when truthy; otherwise raises the message or `"Assertion failed"` |
| `panic` | `(any) -> never` | Raises an error carrying the value |
| `pcall` | `(fn, ...args) -> (bool, any)` | Protected call; compiler intrinsic, not a first-class value |

Prelude bindings are ordinary immutable module bindings and can be shadowed by local declarations. `print` without `ELARA_CAP_STDIO` raises `print is disabled by sandbox capabilities`. Intrinsic module bindings are subject to their capability bits; `fiber`, `gc`, and `sys` telemetry are always available.

The intrinsic modules auto-bound in the prelude are `math`, `string`, `array`, `table`, `bit`, `sys`, `fiber`, and `gc`. Importing them explicitly (for example `import "math" as m`) returns the same frozen table.

## Printing and `tostring`

`tostring(v)` follows these rules:

- `nil` → `"nil"`; `true` → `"true"`; `false` → `"false"`
- `int` → decimal digits
- `float` → shortest round-tripping decimal (`-0.0` renders `"-0"`, `NaN` → `"nan"`, infinities → `"inf"` / `"-inf"`)
- `string` → itself, without quotes
- `tuple` → `"<tuple>"`; `array` → `"<array>"`; `table` → `"<table>"`; `function` → `"<function>"`; `fiber` → `"<fiber>"`; `userdata` → `"<userdata>"`
- `struct`/`enum` without `__tostring` → `"<struct Type>"` / `"<enum Type>"`
- A table metatable `__tostring` or a struct/enum `__tostring` method overrides the defaults; it must return a string, otherwise `__tostring must return a string`

```ela
print(tostring(12), tostring(1.5), tostring(true), tostring([1]), tostring({ a: 1 }))
```

```text
12	1.5	true	<array>	<table>
```

## Conversions

### `int(v)`

- `int` → same value
- `float` → truncates toward zero; must be finite and inside the `i64` range, otherwise `Cannot convert float to int`
- `string` → trims ASCII whitespace, accepts optional `+`/`-`, decimal digits with optional `_`, or prefixes `0x`/`0o`/`0b`; invalid input raises `Cannot convert string to int: '<s>'`
- Any other type → `Cannot convert <type> to int`

### `float(v)`

- `float` → same value
- `int` → nearest `f64` (may round)
- `string` → trims whitespace, accepts a decimal number with optional exponent, and `inf`/`infinity`/`nan` (case-insensitive); invalid input raises `Cannot convert string to float: '<s>'`
- Any other type → `Cannot convert <type> to float`

### `bool(v)`

Returns `false` for `nil` and `false`; `true` for everything else.

### `tonumber(v, base?)`

- With `v` as `int` or `float` and no `base`: returns `v` unchanged
- With `v` as `string` and no `base`: tries `int`, then `float`; returns `nil` on malformed input
- With a `base` in `2..=36`: parses digits in that base as an `int`; invalid base type raises `tonumber base must be an int`, out-of-range base raises `tonumber base must be between 2 and 36`
- Never raises on malformed strings; returns `nil`

```ela
print(int("42"), float("2.5"), tonumber("0xff"), tonumber("3.5"), tonumber("nope"))
```

```text
42	2.5	255	3.5	nil
```

## `math`

Constants: `math.pi`, `math.e`, `math.tau`, `math.inf`, `math.nan`, `math.max_int`, `math.min_int`, `math.max_i48`, `math.min_i48`.

| Function | Description |
| --- | --- |
| `math.abs(x)` | Absolute value, preserving the numeric type |
| `math.floor(x)`, `math.ceil(x)`, `math.trunc(x)`, `math.round(x)` | Rounding to `int` (`round` rounds half away from zero) |
| `math.idiv(a, b)` | Floor division of two `int` values; raises `Division by zero` / `Integer overflow` |
| `math.sqrt(x)`, `math.sin(x)`, `math.cos(x)`, `math.tan(x)` | Transcendental functions returning `float` |
| `math.asin(x)`, `math.acos(x)`, `math.atan(y)`, `math.atan2(y, x)` | Inverse trigonometry returning `float` |
| `math.exp(x)`, `math.log(x, base?)`, `math.log2(x)`, `math.log10(x)` | Exponential and logarithms |
| `math.min(...)`, `math.max(...)` | Variadic numeric selection, preserving the selected type |
| `math.clamp(x, lo, hi)` | Clamps `x` into `[lo, hi]` |
| `math.is_nan(x)`, `math.is_inf(x)`, `math.is_finite(x)` | Numeric predicates |
| `math.random()`, `math.random(n)`, `math.random(lo, hi)` | PRNG returning `float` in `[0,1)`, `int` in `[0,n)`, or `int` in `[lo,hi)` |
| `math.randomseed(seed)` | Seeds the deterministic `xoshiro256**` generator |

Non-numeric arguments raise `math.<fn> expects a number, got <type>`. Transcendental domain errors follow IEEE-754 (`NaN`/`inf`) without raising.

## `string`

Strings are indexed by **byte offset**, 0-based, with negative read indexes normalized. Functions never mutate a string in place.

| Function | Description |
| --- | --- |
| `string.len(s)` | Byte length (same as `#s`) |
| `string.slice(s, start, end?)` | Half-open byte slice `[start, end)`, negative indexes normalized, clamped to `[0, len]` |
| `string.byte(s, idx?)` | Unsigned byte `0..=255` at `idx` (default 0), or `nil` out of range |
| `string.char(...bytes)` | Builds a string from byte ints `0..=255` |
| `string.find(s, sub, start?)` | 0-based byte offset of the first occurrence, or `nil` |
| `string.replace(s, target, repl)` | Replaces every non-overlapping occurrence left to right |
| `string.split(s, sep)` | Splits into a 0-based array of strings; empty `sep` splits into 1-byte strings |
| `string.upper(s)`, `string.lower(s)` | ASCII case mapping |
| `string.trim(s)`, `string.trim_start(s)`, `string.trim_end(s)` | Removes ASCII whitespace from the named ends |
| `string.starts_with(s, prefix)`, `string.ends_with(s, suffix)` | Byte prefix/suffix test |
| `string.rep(s, n, sep?)` | Repeats `s` `n` times with optional separator; `n <= 0` returns `""` |
| `string.is_utf8(s)` | Validates RFC 3629 UTF-8 |
| `string.utf8_len(s)` | Number of Unicode scalar values, or `nil` if invalid UTF-8 |

```ela
let text = "hello world"
let words = string.split(text, " ")
print(#words, words[0], string.find(text, "world"))
print(string.slice("abcdef", 1, 4), string.upper("abc"))
```

```text
2	hello	6
bcd	ABC
```

## `array` and `table`

- `array`: `new`, `push`, `pop`, `insert`, `remove`, `slice`, `contains`, `join`, `reverse`, `sort`, `copy`, `clear`, `concat` — also available as array methods
- `table`: `keys`, `values`, `clone`, `delete`, `clear`, `freeze`, `is_frozen`, `set_metatable`, `get_metatable`

See [Arrays](04-arrays.md) and [Tables](05-tables.md) for full examples.

## `bit`

All arguments must be `int` values; floating-point arguments raise `bit.<fn> expects int arguments`. Operations work on 64-bit two's-complement patterns, and shift/rotation counts are masked with `& 63`.

| Function | Operation |
| --- | --- |
| `bit.band(a, b)`, `bit.bor(a, b)`, `bit.bxor(a, b)`, `bit.bnot(a)` | Bitwise AND, OR, XOR, complement |
| `bit.shl(a, n)`, `bit.shr(a, n)`, `bit.ushr(a, n)` | Shift left, arithmetic right, logical right |
| `bit.rol(a, n)`, `bit.ror(a, n)` | Rotate left/right |
| `bit.count_ones(a)`, `bit.leading_zeros(a)`, `bit.trailing_zeros(a)` | Bit counts |
| `bit.swap_bytes(a)` | Byte-order reversal |

`bit.shr` sign-extends; `bit.ushr` is the only logical right shift (there is no `>>>` operator).

## `sys`

Always available telemetry:

| Name | Description |
| --- | --- |
| `sys.clock_ns()` | Monotonic nanoseconds since state creation |
| `sys.mem_used()` | Current heap bytes allocated |
| `sys.gas_remaining()` | Remaining gas, or `-1` when unlimited |
| `sys.version` | `"Elara 1.0.0"` |

Require `ELARA_CAP_SYS_ENV`:

| Name | Description |
| --- | --- |
| `sys.env(name)` | Environment variable value, or `nil` if unset/non-UTF-8 |
| `sys.args` | Frozen array of script arguments (empty in embedded hosts unless set) |

Under `--sandbox`, telemetry works while `sys.env` and `sys.args` raise `sys.env requires ELARA_CAP_SYS_ENV` / `sys.args requires ELARA_CAP_SYS_ENV`.

## `fiber` and `gc`

- `fiber.create(fn)`, `fiber.resume(f, value?)`, `fiber.yield(value?)`, `fiber.status(f)` — see [Fibers](13-fibers.md)
- `gc.collect()`, `gc.step(budget_us?)`, `gc.bytes_used()`, `gc.pause_budget()`, `gc.set_pause_budget(us)` — see [Garbage Collection](18-garbage-collection.md)

## Arity and type errors

Standard-library functions enforce arity and report messages of the form:

```text
<name> expects <n> argument(s)
<name> expects <n> or <m> arguments
```

Type errors name the expected receiver, for example `array.push expects an array` or `string.slice expects a string`.

## Common mistakes

- **Assuming `tostring` prints array contents** — `tostring([1, 2])` is `"<array>"`; use `array.join` or iterate.
- **Passing floats to `bit` functions** — `bit` accepts only `int`; convert explicitly with `int(x)`.
- **Comparing `string.find` results to 1** — all string indexes and offsets are 0-based byte offsets.
- **Using `tonumber` to validate input going into `int`** — `tonumber` returns `nil` for malformed input; `int` raises. Choose the behavior you want.
- **Expecting `print` in a sandboxed state without `STDIO`** — `print` requires `ELARA_CAP_STDIO`.
