# Tables

Tables are Elara's hash maps. An Elara table is never an array: arrays and tables are separate types. Use tables when you need key/value storage — records, dictionaries, sets, configuration maps, and caches.

Tables are reference values: copying a table variable copies the reference, so both variables point to the same table.

## Creating tables

Tables use braces and key/value pairs:

```ela
let empty = {}
let user = { name: "Ada", age: 36 }
let mixed = { name: "Ada", "role": "admin" }
```

- Keys that are bare identifiers or string literals are written as `key: value`
- Keys can be computed with `[expr]`, evaluated left to right:

```ela
let field = "score"
let stats = { [field]: 10, [field + "_max"]: 100 }
print(stats.score, stats.score_max)
```

```text
10	100
```

- `{ x }` is shorthand for `{ x: x }`:

```ela
let name = "Elara"
let info = { name }
print(info.name)
```

```text
Elara
```

- Duplicate keys keep the last value
- Table literals are not frozen

### Valid keys

A table key can be a `bool`, an `int`, a non-`NaN` `float`, a `string`, an `array`, a `table`, a `function`, a `fiber`, or `userdata`. Keys are compared by value for numbers and strings, and by identity for reference types.

- `nil` and `NaN` keys raise `Invalid table key: nil or NaN`
- `struct`, `enum`, and `tuple` keys raise `Invalid table key: <type>`
- Numeric keys unify across `int` and `float`: `t[1]` and `t[1.0]` refer to the same entry

Unlike arrays, table negative indexes are ordinary keys: `t[-1]` is the key `-1`, not the last entry.

## Reading and writing entries

Read with `t[key]` or `t.field`. Field access is sugar for a string key:

```ela
let user = { name: "Ada", age: 36 }
print(user.name, user["name"], user.missing)
```

```text
Ada	Ada	nil
```

Writing with `t[key] = value`:

- An existing key is replaced
- An absent key is inserted
- Assigning `nil` to an existing key **deletes** it
- Assigning `nil` to a missing key is a no-op

```ela
let user = { name: "Ada", age: 36 }
user.age = 37
user.role = "admin"
user.age = nil
print(#user, "role" in user, "age" in user)
```

```text
2	true	false
```

Reading a missing key returns `nil` unless a metatable provides `__index` (see [Metatables and Metamethods](06-metatables.md)).

## Length and membership

- `#t` returns the number of active entries as an `int` in O(1)
- `k in t` returns `true` when `k` is an existing key

```ela
let scores = { alice: 10, bob: 20 }
print(#scores, "alice" in scores, "carol" in scores)
```

```text
2	true	false
```

`#t` is the entry count, not the largest integer key and not a list length.

## Iterating tables

`for` over a table with one binding yields values; with two bindings it yields key and value:

```ela
let scores = { alice: 10, bob: 20 }
for value in scores {
    print(value)
}
for name, score in scores {
    print("{name}={score}")
}
```

Iteration order is deterministic for a given VM hash seed and table contents, but it is **not** insertion order. Do not rely on a specific ordering across runs or after mutations.

- Updating the value of an existing key during iteration is allowed
- Inserting or removing keys, or rehashing, raises `Table modified during iteration`

```ela
let scores = { alice: 10 }
let (ok, err) = pcall(fn() {
    for name, score in scores {
        scores["bob"] = 20 // inserting bumps the version
    }
})
print(ok, err)
```

```text
false	Table modified during iteration
```

## Frozen tables

Frozen tables reject every mutation. Module exports tables are frozen automatically; you can freeze your own tables with `table.freeze`:

```ela
let config = table.freeze({ debug: false })
print(table.is_frozen(config))          // true
let (ok, err) = pcall(fn() { config.debug = true })
print(ok, err)                          // false  Cannot modify frozen table
```

Freezing is idempotent and cannot be undone. `table.clone` returns an unfrozen copy.

## The `table` module

| Function | Behavior |
| --- | --- |
| `table.keys(t)` | New array of all active keys in iteration order |
| `table.values(t)` | New array of all active values in the same order |
| `table.clone(t)` | Shallow copy of entries and metatable; the copy is not frozen |
| `table.delete(t, k)` | Removes key `k`; returns `true` if it existed |
| `table.clear(t)` | Removes all entries |
| `table.freeze(t)` | Freezes `t` and returns it |
| `table.is_frozen(t)` | Returns `true` if `t` is frozen |
| `table.set_metatable(t, mt)` | Sets the metatable (table or `nil`); returns `t` |
| `table.get_metatable(t)` | Returns the metatable or `nil` |

## Choosing tables and arrays

- Use an **array** for an ordered sequence accessed by numeric index
- Use a **table** for named fields, dynamic keys, sparse data, or lookups
- A table can still represent a list with numeric keys, but it is a hash map: `#` counts entries and `pop`/`push` do not exist

## Common mistakes

- **Expecting insertion order** — table iteration order is hash-based. Sort `table.keys(t)` if you need a defined presentation order.
- **Reading missing keys as `false`** — missing keys return `nil`, which is falsy, but `t[k] == false` only matches entries explicitly set to `false`.
- **Expecting `t.field` to call methods** — on a table, `t.thing(...)` looks up the key `"thing"` and calls it if it is a function; `obj:method()` passes the receiver for struct/enum types.
- **Mutating during iteration** — adding or deleting keys mid-loop raises `Table modified during iteration`.
- **Using `nil` or `NaN` as keys** — both are rejected with `Invalid table key: nil or NaN`.
