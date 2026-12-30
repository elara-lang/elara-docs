# Getting Started

Welcome to Elara! Elara is a modern, fast, embeddable scripting language with a register-based virtual machine. It is written in Rust with zero external crates and targets C99/C++ hosts that want a small, explicit scripting core with predictable semantics.

This chapter orients you: what Elara is, the design choices behind it, how to build and run it, and how to read the rest of this guide.

## What Elara is

Elara is built around a tiny core, C99/C++ embedding, first-class functions, cooperative fibers, ahead-of-time bytecode, and zero runtime dependencies, with a set of explicit design choices:

- **0-based indexing** for arrays and byte strings; negative read indexes count from the end
- **Lexical bindings** with `let` (immutable), `var` (mutable), and `const` (compile-time constant); there is no global table
- **`{ }` blocks** with explicit lexical scopes
- **Separate collections**: dense 0-based `array` and hash `table`, so `#` is always O(1)
- **Nominal types**: `struct` and algebraic `enum` declarations with methods
- **Optional type annotations** checked gradually at compile time and runtime
- **Pattern matching** with guards and destructuring
- **Tuples, variadics, and spread** as first-class values instead of multiple-return quirks
- **`defer` cleanup**, arbitrary error payloads, `pcall`, and stack traces
- **Cooperative fibers** with values in and out
- **Deterministic sandboxing**: instruction gas, memory ceiling, and capability bits
- **Ahead-of-time bytecode** (`.elac`) with CRC32C and a static verifier
- **A direct 0-based C99/C++ API** (`elara.h`) for embedding

## Design choices at a glance

| Area | Elara behavior |
| --- | --- |
| Indexing | 0-based arrays and byte strings; negative read indexes normalize to `len - k` |
| Bindings | Lexical `let`, `var`, `const`; no implicit globals; undeclared identifiers are compile errors |
| Blocks | Mandatory `{ }` blocks with lexical scopes |
| Inequality | `!=` only; `~=` is a lexical error |
| Bitwise operators | Native `& \| ^ ~ << >>` operators on `int` |
| Collections | Separate dense `array` and hash `table` types; `#` is always O(1) |
| Types | Nominal `struct` and `enum` declarations with methods and pattern matching |
| Annotations | Optional type annotations with gradual checking |
| Patterns | `match` expressions, struct/enum/array/tuple patterns, destructuring |
| Strings | `"text {expr}"` interpolation in double-quoted and multiline strings |
| Multiple values | First-class tuples, `...rest` variadics, and `...` spread |
| Errors | Any value can be thrown; `pcall` returns `(bool, value)` |
| Cleanup | `defer { ... }` and `defer let` with `__close` |
| Bytecode | `.elac` format with CRC32C, static verifier, and debug stripping |
| Sandbox | Instruction gas, hard heap ceiling, and capability bits |

## Installing Elara

You need Rust 1.85 or newer (`cargo`, `rustc`, `rustfmt`, `clippy`) to build from source. A C99 compiler such as `cc` is only needed for the C FFI and native library examples.

Build the release toolchain with `make build-linux`, or `make build` for a debug build:

```bash
git clone <repository-url> elara
cd elara
make build-linux
```

The build produces `target/release/elara` (interpreter and REPL), `target/release/elarac` (AOT bytecode compiler), and the host libraries `libelara.a` and `libelara.so`. Install the binaries to `~/.local/bin` or `/usr/local/bin`, or build a `.deb` package:

```bash
make install
make install-system
make deb
```

Check that everything works:

```bash
./target/release/elara --version
```

```text
Elara 1.0.0
```

## Your first program

Evaluate a one-line program directly:

```bash
./target/release/elara -e 'print("hello, Elara")'
```

```text
hello, Elara
```

For anything larger, save a `.ela` source file and run it. Create `hello.ela`:

```ela
let language = "Elara"
let version = 1

print("hello from {language} {version}.0!")

var total = 0
for i in 1..4 {
    total += i
}
print("1 + 2 + 3 = {total}")
```

Run it:

```bash
./target/release/elara hello.ela
```

```text
hello from Elara 1.0.0!
1 + 2 + 3 = 6
```

Run `elara` with no arguments to start the interactive REPL:

```bash
./target/release/elara
```

## How to read this guide

The chapters build on each other, so reading in order works well:

1. Start with **Syntax**, **Values and Types**, and **Arrays** to learn the core language.
2. Continue with **Tables**, **Metatables**, and **Type Annotations**.
3. Learn control flow, patterns, functions, `defer`, errors, and fibers.
4. Move on to modules, the search path, the standard library, and the CLI.
5. Finish with garbage collection, embedding, and the complete worked example.

Each chapter has an English file under `guide/en/` and a Brazilian Portuguese twin under `guide/pt/` with the same file name, headings, and code blocks. Every example is self-contained unless a chapter says otherwise.

> Tip: keep `elara -e '<code>'` handy while experimenting. It is the fastest way to check how an operator, pattern, or standard-library call behaves.
