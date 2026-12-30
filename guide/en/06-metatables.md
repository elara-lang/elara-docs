# Metatables and Metamethods

Metatables let a table customize how operators and lookups behave. Each table can point to one other table — its metatable — and the VM looks up special keys there when an operation does not have a built-in meaning.

`struct` and `enum` types support the same hook names as methods on the type. This chapter starts with tables.

## Setting and reading metatables

Use `table.set_metatable(t, mt)` where `mt` is a table or `nil`:

```ela
let meta = { __tostring: fn(target) { return "a custom value" } }
let value = {}
table.set_metatable(value, meta)
print(tostring(value))
print(table.get_metatable(value) == meta)
```

```text
a custom value
true
```

A non-table metatable raises `Metatable must be a table or nil`. Frozen tables reject metatable changes with `Cannot modify frozen table`.

## Read fallbacks with `__index`

When a key is absent, Elara checks the metatable's `__index` entry:

- If `__index` is a **function**, it is called as `__index(table, key)` and its result is returned
- If `__index` is a **table**, the lookup continues on that table (recursively, up to 100 levels)
- If `__index` is absent, the read returns `nil`

```ela
let defaults = { color: "blue" }
let config = {}
table.set_metatable(config, { __index: defaults })
print(config.color, config.size)
```

```text
blue	nil
```

An `__index` that is neither a function nor a table raises `__index must be a table or function`. Chains deeper than 100 metatables raise `Metatable chain too deep`.

Using a backing table is a clean way to provide defaults without copying entries.

## Write fallbacks with `__newindex`

`__newindex` only runs when the key is **absent**. Assigning to an existing key updates the table directly.

- If `__newindex` is a **function**, it is called as `__newindex(table, key, value)`
- If `__newindex` is a **table**, the write is redirected to that table (recursively, up to 100 levels)

```ela
let backing = {}
let meta = { __index: backing, __newindex: backing }
let object = {}
table.set_metatable(object, meta)

object.name = "Elara"
print(object.name, backing.name)
```

```text
Elara	Elara
```

With this pattern, all reads and writes live in `backing` while `object` stays empty.

Be careful inside a function `__newindex`: writing a **new** key on the original table triggers `__newindex` again and can recurse until `Metatable chain too deep`. Write to the backing table instead.

## Arithmetic metamethods

When a binary operator cannot be applied to its operands, Elara looks for the metamethod on the left operand's metatable, then on the right operand's metatable:

| Metamethod | Operator |
| --- | --- |
| `__add(a, b)` | `+` |
| `__sub(a, b)` | `-` |
| `__mul(a, b)` | `*` |
| `__div(a, b)` | `/` |
| `__mod(a, b)` | `%` |
| `__pow(a, b)` | `**` |
| `__unm(a)` | unary `-` |

The metamethod result is returned as-is; there is no automatic conversion.

```ela
fn vec_add(left, right) {
    return { x: left.x + right.x, y: left.y + right.y }
}

let meta = { __add: vec_add }
let a = { x: 1, y: 2 }
let b = { x: 3, y: 4 }
table.set_metatable(a, meta)
table.set_metatable(b, meta)

let sum = a + b
print(sum.x, sum.y)
```

```text
4	6
```

If neither operand has the metamethod, the operation raises `Attempt to perform '<op>' on <typeA> and <typeB>`.

## Comparison metamethods

| Metamethod | Operator |
| --- | --- |
| `__eq(a, b)` | `==`, `!=` |
| `__lt(a, b)` | `<`, and `>` via `b < a` |
| `__le(a, b)` | `<=`, and `>=` via `b <= a` |

`__eq` is only consulted when both operands are tables; a table compared to a non-table is simply `false`. The result of `__eq` is tested for truthiness.

```ela
let meta = {
    __eq: fn(left, right) { return left.value == right.value },
    __lt: fn(left, right) { return left.value < right.value },
    __le: fn(left, right) { return left.value <= right.value },
}

let a = { value: 1 }
let b = { value: 2 }
table.set_metatable(a, meta)
table.set_metatable(b, meta)

print(a == b, a < b, a > b)
```

```text
false	true	false
```

Native comparisons cover numbers (with `NaN` comparisons always false), strings (byte order), and booleans (`false < true`). Mixed non-metatable types raise `Attempt to compare <typeA> and <typeB>`.

## `__call`, `__len`, and `__tostring`

- **`__call(self, args...)`** lets a table be called like a function. If `__call` is not callable, the error is `__call must be a function`.
- **`__len(self)`** overrides `#t`. It must return an `int`, otherwise `__len must return an int`.
- **`__tostring(self)`** is used by `tostring(t)` and string interpolation. It must return a `string`, otherwise `__tostring must return a string`.

```ela
let meta = {
    __tostring: fn(value) { return "Value({value.v})" },
    __len: fn(value) { return value.v * 2 },
    __call: fn(value, amount) { return value.v + amount },
}

let box = { v: 5 }
table.set_metatable(box, meta)
print(tostring(box), #box, box(10))
```

```text
Value(5)	10	15
```

Interpolation also respects `__tostring`:

```ela
print("box is {box}")
```

## `__close` and `__mode`

Two metatable keys have special roles outside operators:

- **`__close(self, err)`** is called when a value declared with `defer let`/`defer var` leaves scope. See [Defer and Resource Cleanup](11-defer.md).
- **`__mode`** marks a table as weak for the garbage collector. `"k"` makes keys weak, `"v"` makes values weak, and `"kv"` makes both weak. See [Garbage Collection](18-garbage-collection.md).

## Metamethods on structs and enums

Struct and enum types may declare methods with the same hook names:

```ela
type Box = struct { v: int }

fn Box:__add(other: Box) -> Box {
    return Box { v: self.v + other.v }
}

fn Box:__tostring() -> string {
    return "Box({self.v})"
}

let a = Box { v: 1 }
let b = Box { v: 2 }
print(tostring(a + b))
```

```text
Box(3)
```

Supported hook names on structs/enums: `__add`, `__sub`, `__mul`, `__div`, `__mod`, `__pow`, `__unm`, `__eq`, `__lt`, `__le`, `__len`, `__tostring`, and `__close`.

`__index` and `__newindex` do **not** apply to struct fields: reading an unknown field is an error. Enum hooks are looked up on the enum type.

## Metatable rules and errors

- Chain depth for `__index`/`__newindex` tables is limited to 100 (`Metatable chain too deep`)
- `__index`/`__newindex` must be a table or a function
- `__call` must be callable when the value is called
- `__len` must return an `int`; `__tostring` must return a `string`
- Mutating a frozen table, including changing its metatable, raises `Cannot modify frozen table`
- Metamethods are looked up at runtime on every operation; cache-heavy code should keep hot paths simple

## Common mistakes

- **Forgetting that `__newindex` only fires for absent keys** — updating an existing key never calls it.
- **Recursive `__newindex`** — writing a new key on the original table inside the function recurses; redirect to a backing table.
- **Expecting `__eq` with mixed types to run** — table vs non-table is `false` without calling `__eq`.
- **Using a field name that collides with a metamethod** — `__add`, `__index`, and friends have special meaning in a metatable; regular data keys are unaffected.
