# Syntax and Lexical Structure

This chapter describes what a `.ela` file looks like before the language semantics come into play: comments, literals, identifiers, operators, statement boundaries, and precedence.

## Source files and comments

Source files use the `.ela` extension and are UTF-8 encoded. A UTF-8 BOM at the start of the file and a Unix shebang line (`#!...`) on line 1 are skipped automatically.

Elara has two comment forms:

```ela
// a line comment runs to the end of the line
/* block comments /* can be nested */ arbitrarily */
```

A block comment that reaches the end of the file before its closing `*/` reports `Unterminated block comment`.

## Identifiers and keywords

Identifiers match `[A-Za-z_][A-Za-z0-9_]*` and are limited to 255 bytes. Identifiers starting with an underscore are ordinary identifiers; `_` alone is reserved for wildcard patterns.

The 29 keywords are:

```text
and as break const continue defer else enum export false fn for if
import in let loop match nil not or return self struct true type var
while yield
```

Type names such as `int`, `string`, `array`, and `table` are **not** keywords. They are ordinary identifiers resolved in the built-in type namespace, and they can also be used as ordinary variable names.

## Numbers

Integer literals can be written in four bases, with underscores separating digits:

```ela
let decimal = 1_000_000
let hex = 0xFF_00
let binary = 0b1010_0101
let octal = 0o755
```

Integer literals are signed 64-bit values. A literal outside the `i64` range reports `Integer literal out of range`.

Float literals use a fractional part, an exponent, or both:

```ela
let pi = 3.14159
let tiny = 1e-9
let large = 2.5E+12
```

A leading `-` is always the unary minus operator, never part of the literal. The sequence `1..10` lexes as the integer `1`, the range token `..`, and the integer `10` — never as a float.

## Strings, escapes and interpolation

Elara has three string forms:

| Form | Delimiters | Escapes | Interpolation | Multiline |
| --- | --- | --- | --- | --- |
| Double-quoted | `"..."` | yes | yes | no |
| Triple-quoted | `"""..."""` | yes | yes | yes |
| Raw | `'...'` | only `\'` and `\\` | no | yes |

Double-quoted and triple-quoted strings support these escapes: `\"`, `\\`, `\{`, `\}`, `\n`, `\r`, `\t`, `\0`, `\xHH` (exactly two hex digits), and `\u{H...H}` (1 to 6 hex digits). Any other escape reports `Invalid string escape sequence`.

A `{expr}` inside a double-quoted or triple-quoted string is interpolated:

```ela
let name = "Elara"
let version = 1
let banner = "Welcome to {name} {version}.0!"
print(banner)
```

```text
Welcome to Elara 1.0.0!
```

Braces inside the interpolated expression nest normally. Use `\{` and `\}` when you want literal braces. Interpolation can nest up to 16 levels deep; deeper nesting reports `Maximum string interpolation depth (16) exceeded`.

### Raw and multiline strings

Triple-quoted strings preserve newlines and are handy for formatted blocks of text:

```ela
let report = """
name: {name}
version: {version}
"""
```

Single-quoted strings are raw: they allow literal newlines and only recognize `\'` and `\\`. They never interpolate:

```ela
let literal = 'braces {stay} untouched'
```

## Operators and punctuation

Delimiters:

```text
( ) { } [ ] , . .. ..= ... : ; ? -> => =
```

Operators:

```text
+ - * / % ** == != < <= > >= and or not ?? ?: in #
& | ^ ~ << >>
+= -= *= /= %= **= &= |= ^= <<= >>=
```

| Group | Tokens |
| --- | --- |
| Arithmetic | `+ - * / % **` |
| Comparison | `== != < <= > >=` |
| Logical | `and or not` |
| Bitwise | `& \| ^ ~ << >>` |
| Assignment | `= += -= *= /= %= **= &= \|= ^= <<= >>=` |
| Postfix and access | `() [] . :method()` |
| Other | `?? ?: in #` |
| Delimiters | `( ) { } [ ] , . .. ..= ... : ; ? -> =>` |

Two sequences are rejected by the lexer:

- `~=` reports `Invalid operator '~='; use '!=' for inequality`
- `&&` and `||` report `Use 'and'/'or' instead of '&&'/'||'`

Any other unexpected character reports `Unexpected character`.

## Statements, blocks and terminators

Statements are separated by a newline or a semicolon. Blocks are always delimited by `{ }`, and declarations inside a block live in that block's scope.

```ela
let result = if 3 > 2 {
    "yes"
} else {
    "no"
}
```

The empty statement `;` is allowed and ignored. A trailing `;` after an expression statement suppresses the block value of that expression (useful when a block would otherwise return a value). Newlines are ignored inside `(...)`, `[...]`, and table literals, so you can format them freely:

```ela
let numbers = [
    1,
    2,
    3,
]
```

`if` and `match` are expressions, so they can be used wherever a value is expected.

## Operator precedence

Operators are ordered from lowest (1) to highest (18) precedence:

| Level | Category | Operators | Associativity |
| :---: | --- | --- | :---: |
| 1 | Assignment (statement-level) | `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `**=`, `&=`, `\|=`, `^=`, `<<=`, `>>=` | Right |
| 2 | Ternary | `? :` | Right |
| 3 | Nil coalescing | `??` | Right |
| 4 | Logical OR | `or` | Left |
| 5 | Logical AND | `and` | Left |
| 6 | Equality | `==`, `!=` | Left |
| 7 | Relational | `<`, `<=`, `>`, `>=`, `in` | Left |
| 8 | Bitwise OR | `\|` | Left |
| 9 | Bitwise XOR | `^` | Left |
| 10 | Bitwise AND | `&` | Left |
| 11 | Shift | `<<`, `>>` | Left |
| 12 | Range (for header only) | `..`, `..=`, `:step` | Non-associative |
| 13 | Additive | `+`, `-` | Left |
| 14 | Multiplicative | `*`, `/`, `%` | Left |
| 15 | Exponentiation | `**` | Right |
| 16 | Prefix unary | `not`, `-`, `~`, `#` | Right |
| 17 | Postfix and access | `()`, `[]`, `.`, `:method()` | Left |
| 18 | Primary | literals, identifiers, `()`, `[]`, `{}`, `match`, `if` | — |

Assignment is a statement, not an expression: `x = 1` is valid as a statement, but `f(x = 1)` is a syntax error.

## Ranges

Ranges (`..`, `..=`, and an optional `:step`) are valid only as the direct iterator expression of a `for` loop. Using a range anywhere else reports `Range expression is only valid in a for loop`.

```ela
for i in 0..5 {
    // 0, 1, 2, 3, 4
}
for i in 0..=5 {
    // 0, 1, 2, 3, 4, 5
}
for i in 10..0:-2 {
    // 10, 8, 6, 4, 2
}
```
