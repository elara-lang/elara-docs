# Arrays

Arrays are dense, 0-based, mutable sequences. They are the go-to collection when you need ordered elements and fast indexing.

Arrays are reference values: assigning an array to another variable copies the reference, so both variables point to the same array.

## Creating arrays

Write elements between square brackets. Elements are evaluated left to right. A spread element (`...expr`) inserts all elements of another array at that position:

```ela
let numbers = [10, 20, 30]
let copy = [0, ...numbers, 40]
print(#copy, copy[0], copy[3], copy[4])
```

```text
5	0	30	40
```

The spread expression must be an array; anything else reports `Spread value must be an array`.

You can also create an empty array with an optional capacity hint:

```ela
let empty = array.new()
let reserved = array.new(16)
```

## Reading and writing elements

Reading `a[i]` follows these rules:

- `i` must be an `int`; otherwise the error is `Array index must be an int, got <type>`
- A negative index `-k` normalizes to `#a - k`
- An index inside `0 .. #a` returns the element
- Any other index returns `nil`

```ela
let numbers = [10, 20, 30]
print(numbers[0], numbers[-1], numbers[99])
```

```text
10	30	nil
```

Writing `a[i] = value`:

- `i` must be an `int`
- A negative index `-k` normalizes to `#a - k`
- An in-range index replaces the element
- `i == #a` appends the value at the end
- Any other index raises `Array index out of bounds`

```ela
let numbers = [10, 20]
numbers[0] = 11
numbers[2] = 30
print(numbers[0], numbers[1], numbers[2], #numbers)
```

```text
11	20	30	3
```

Note that `let` only makes the **binding** immutable. The array behind it can still be mutated; only reassigning the variable itself is forbidden.

## Length and membership

- `#a` returns the number of elements as an `int` in O(1)
- `x in a` returns `true` when some element equals `x` using value equality (`20 == 20.0`, so `20.0 in [10, 20]` is `true`)
- `a.contains(x)` does the same through the `array` module

```ela
let numbers = [10, 20, 30]
print(#numbers, 20 in numbers, 20.0 in numbers, 99 in numbers)
```

```text
3	true	true	false
```

## Equality

Array equality is identity, not structural:

```ela
let a = [1, 2]
let b = [1, 2]
print(a == b, a == a, a != b)
```

```text
false	true	true
```

If you need to compare contents, compare lengths and elements (or use `array` helpers).

## Iterating

A `for` loop over an array can bind only the value, or both index and value:

```ela
let letters = ["a", "b", "c"]

for value in letters {
    print(value)
}

for index, value in letters {
    print("{index}: {value}")
}
```

```text
a
b
c
0: a
1: b
2: c
```

- Iteration runs in index order `0 .. #a - 1`
- The iterable expression is evaluated once
- The loop variables are fresh immutable bindings per iteration, so closures capture distinct values
- Replacing an element during iteration is allowed
- Structural mutation during iteration (append, pop, insert, remove, resize, clear) raises `Array modified during iteration`

```ela
let numbers = [1, 2, 3]
let (ok, err) = pcall(fn() {
    for value in numbers {
        numbers[3] = 4 // appending bumps the version
    }
})
print(ok, err)
```

```text
false	Array modified during iteration
```

## The `array` module

The `array` module provides 0-based helper functions. Index arguments normalize negative values the same way as `a[i]`.

| Function | Behavior |
| --- | --- |
| `array.new(cap?)` | Creates an empty array, optionally reserving `cap` slots |
| `array.push(a, v)` | Appends `v`; returns the new length |
| `array.pop(a)` | Removes and returns the last element, or `nil` if empty |
| `array.insert(a, i, v)` | Inserts `v` before index `i` (`0..=len`) |
| `array.remove(a, i)` | Removes and returns the element at `i` |
| `array.slice(a, start, end?)` | Returns a new array with elements `[start, end)` |
| `array.contains(a, v)` | Returns `true` if an element equals `v` |
| `array.join(a, sep?)` | Joins `tostring` of elements with `sep` (default `""`) |
| `array.reverse(a)` | Reverses in place and returns `a` |
| `array.sort(a, cmp?)` | Sorts in place; returns `a` |
| `array.copy(a)` | Shallow-copies the elements into a new array |
| `array.clear(a)` | Removes all elements |
| `array.concat(a, b)` | Returns a new array with `a` followed by `b` |

## Array method sugar

The same functions are available as methods on array receivers:

```ela
let numbers = [3, 1, 2]
numbers.push(4)
print(numbers.join("-"))   // 3-1-2-4
print(numbers.pop())       // 4
numbers.sort()
print(numbers.join(","))   // 1,2,3
let first = numbers.slice(0, 2)
print(first.join(","))     // 1,2
```

Available methods: `push`, `pop`, `insert`, `remove`, `slice`, `contains`, `join`, `reverse`, `sort`, `copy`, `clear`, and `concat`.

Methods are sugar only; `a.push(v)` and `array.push(a, v)` are the same call and produce the same errors.

## Sorting and comparators

`array.sort(a)` sorts in ascending order using `<`. To customize the order, pass a comparator function receiving two elements and returning truthy when the first should come before the second:

```ela
let numbers = [3, 1, 4, 2]
numbers.sort(fn(left, right) { return left > right })
print(numbers.join(",")) // 4,3,2,1
```

The sort is stable, works in place, and returns the array itself.

## Slicing, copying and concatenating

```ela
let source = [10, 20, 30, 40]
let start = source.slice(1)          // [20, 30, 40]
let middle = source.slice(1, 3)      // [20, 30]
let tail = source.slice(-2)          // [30, 40]
let combined = source.concat([50])   // [10, 20, 30, 40, 50]
let clone = source.copy()            // shallow copy
```

Slices clamp `start` and `end` to `[0, len]`; when the normalized `start >= end`, the result is `[]`. `copy` is shallow: nested arrays or tables are still shared.

## Common mistakes

- **Out-of-bounds writes** — only replacing an existing index or appending at `len` is allowed; `a[len + 1] = v` raises `Array index out of bounds`.
- **Negative write indexes** — `a[-1] = v` replaces the last element, but `a[-len - 1] = v` is out of bounds.
- **Expecting structural equality** — `[1, 2] == [1, 2]` is `false`; arrays compare by identity.
- **Appending with `push` during iteration** — append raises `Array modified during iteration`; replace an element instead or mutate after the loop.
- **Assuming `pop` on an empty array errors** — it returns `nil`.
