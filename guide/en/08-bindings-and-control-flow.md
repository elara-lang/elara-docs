# Bindings and Control Flow

Elara has no global table. Every identifier resolves to a lexical binding, a parameter, `self`, a module binding, or a prelude name. Using an undeclared identifier fails compilation with `Undeclared identifier '<name>'` — typos never silently create globals.

## `let`, `var`, and `const`

```ela
let name = "Elara"       // immutable binding
var count = 0            // mutable binding
const limit = 100        // compile-time constant
```

- `let` bindings are immutable; assigning reports `Cannot assign to let binding '<name>'`
- `var` bindings are mutable
- `const` values are compile-time constants folded into the code; they allocate no runtime slot and cannot be assigned (`Cannot assign to const '<name>'`)
- `let x` and `var x` without an initializer start as `nil`
- `const` requires an initializer

`const` initializers must be compile-time constants: literals (except interpolated strings), unary `-`, `~`, `not`, `#` over constant strings, binary operators over constants, and references to other `const` values.

```ela
const LIMIT = 3
let title = "Elara"
var count = 2
count += LIMIT
print("{title}: {count}")
```

```text
Elara: 5
```

## Scoping and shadowing

- Each block `{ }` introduces a lexical scope
- Shadowing is allowed in nested blocks
- Two bindings with the same name in one block report `Duplicate binding '<name>' in this scope`
- A binding is not in scope in its own initializer (`Cannot read local variable in its own initializer`)

```ela
let value = 1
{
    let value = 2
    print(value)   // 2
}
print(value)       // 1
```

Closures capture outer bindings by reference; loop variables and per-iteration bindings are fresh cells per iteration.

## Destructuring

`let` and `var` accept any pattern:

```ela
type Point = struct { x: int, y: int }
let (ok, value) = (true, 42)
let Point { x, y } = Point { x: 3, y: 4 }
var [first, ..rest] = [1, 2, 3, 4]
print(ok, value, x, y, first, #rest)
```

```text
true	42	3	4	1	3
```

A failed pattern reports `Pattern match failed`. All names introduced by one declaration share its mutability, and `const` requires a single identifier.

Patterns are covered in detail in [Pattern Matching](09-pattern-matching.md).

## Assignment and places

The left-hand side of `=` or a compound assignment must be a **place**:

- an identifier bound by `var`, a mutable upvalue, or a mutable module binding
- `expr[index]` for an array element or table entry
- `expr.field` for a table entry or struct field

Any other target reports `Invalid assignment target`. Assignment is a statement, not an expression: `f(x = 1)` is a syntax error.

```ela
var total = 0
let numbers = [1, 2, 3]
numbers[0] = 10
let record = { count: 5 }
record.count = 7
print(numbers[0], record.count)
```

```text
10	7
```

## Compound assignment

The compound assignment operators are `+=`, `-=`, `*=`, `/=`, `%=`, `**=`, `&=`, `|=`, `^=`, `<<=`, and `>>=`.

```ela
var total = 0
total += 5
total *= 2
print(total)
```

```text
10
```

The base object and key of the place are evaluated **exactly once**, in order: base, key, read, right-hand side. This matters when the index expression is expensive or has side effects.

## `if` expressions

`if` is an expression, so it produces a value:

```ela
let n = 0
let label = if n < 0 {
    "neg"
} else if n == 0 {
    "zero"
} else {
    "pos"
}
print(label)
```

```text
zero
```

- The condition is evaluated once and tested for truthiness
- The selected branch yields its block value
- A missing `else` yields `nil`
- `if` may be used as an expression or as a statement

## `while` and `loop`

```ela
var count = 0
while count < 3 {
    count += 1
}

var attempts = 0
loop {
    attempts += 1
    if attempts == 2 {
        break
    }
}
print(count, attempts)
```

```text
3	2
```

- `while` evaluates its condition before each iteration
- `loop` repeats until `break`
- Loops used as expressions yield `nil`

## `for` over ranges

Numeric ranges are written only in a `for` header:

```ela
for i in 0..10 {
    // 0, 1, ..., 9
}
for i in 1..=3 {
    // 1, 2, 3
}
for i in 10..0:-2 {
    // 10, 8, 6, 4, 2
}
for x in 0.0..1.0:0.25 {
    // 0.0, 0.25, 0.5, 0.75
}
```

- Syntax: `for IDENT in Start (.. | ..=) End [: Step]`
- Start, end, and step are evaluated once, in that order
- `..` excludes the end; `..=` includes it
- Step defaults to 1; step 0 reports `Range step cannot be zero`
- Bounds must be numbers (`Range bound must be a number, got <type>`)
- If all three are `int`, the loop variable is `int`; if any is `float`, the loop works with `float` values
- The loop variable is a fresh immutable binding per iteration; range loops require a plain identifier

## `for` over iterables

Arrays, tables, and strings can be iterated directly:

```ela
for value in [10, 20] {
    print(value)
}

for key, value in [10, 20] {
    print("{key}={value}")
}

for ch in "ab" {
    print(ch)
}
```

```text
10
20
0=10
1=20
a
b
```

- `array`: single binding yields elements in index order; two bindings yield index and element
- `table`: single binding yields values; two bindings yield key and value (hash order, not insertion order)
- `string`: single binding yields 1-byte strings in byte order; two bindings yield byte index and 1-byte string
- Any other type reports `Cannot iterate over <type>`
- Structural mutation during iteration reports `Array modified during iteration` or `Table modified during iteration`
- Replacing an existing element or key value during iteration is allowed

## `break`, `continue`, and `return`

- `break` exits the innermost `while`, `loop`, or `for`
- `continue` jumps to the next iteration of the innermost loop
- `break` or `continue` outside a loop reports `break outside loop` or `continue outside loop`
- `return` exits the innermost function or method; without an expression it returns `nil`
- `return` at module top level reports `return outside function`

```ela
var evens = 0
for i in 0..6 {
    if i % 2 != 0 {
        continue
    }
    evens += 1
}
print(evens)
```

```text
3
```

## Statement terminators

- Statements are separated by `;` or a newline
- Newlines are ignored inside `(...)`, `[...]`, and table literals
- A trailing `;` makes the preceding expression statement produce no block value
- Empty statements (`;`) are allowed and ignored
- When two statements cannot merge, a missing separator reports `Expected ';' or newline between statements`

## Common mistakes

- **Mutating a `let` binding** — use `var` for values that change; remember that mutating an **array or table** behind a `let` binding is still allowed.
- **Declaring two variables with the same name in one block** — use nested blocks for shadowing, or choose another name.
- **Using a range outside `for`** — ranges are not values; write a loop or an `array`.
- **Forgetting `break` in a `loop`** — `loop` is infinite until `break`.
- **Assuming a `for` variable is mutable** — loop bindings are immutable and fresh per iteration.
