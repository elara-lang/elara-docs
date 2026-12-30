# Elara — The User Guide

Friendly, example-driven guide to the Elara 1.0.0 scripting language, from your first program to embedding the VM in C/C++.

## Highlights

- Step-by-step introduction with runnable examples and expected output
- Covers every language feature: bindings, pattern matching, closures, tables, metamethods, defer, errors, fibers, and modules
- Documents the prelude, standard library, CLI tools, REPL, search paths, and sandbox limits
- Explains garbage collection, weak tables, and host embedding through the C99/C++ API
- Ends with a complete worked project that combines the pieces
- Keeps English and Brazilian Portuguese chapters in lockstep

## Overview

Elara is a modern, fast, embeddable scripting language and register-based virtual machine written in Rust with zero external crates. It combines a small core and C99/C++ embedding with an explicit, predictable design: indexing is 0-based, bindings are lexical (`let`, `var`, `const`), blocks use braces, collections are split into explicit `array` and `table` types, and structs, enums, and pattern matching are built into the language.

This repository is the user guide for Elara 1.0.0. Each chapter explains one area of the language or toolchain, shows working code, and calls out common mistakes. The companion reference material for the language, architecture, and C API lives in the Elara project's own `docs/` directory.

## Table of Contents

1. [Getting Started](guide/en/01-getting-started.md)
2. [Syntax and Lexical Structure](guide/en/02-syntax.md)
3. [Values and Types](guide/en/03-values-and-types.md)
4. [Arrays](guide/en/04-arrays.md)
5. [Tables](guide/en/05-tables.md)
6. [Metatables and Metamethods](guide/en/06-metatables.md)
7. [Type Annotations](guide/en/07-type-annotations.md)
8. [Bindings and Control Flow](guide/en/08-bindings-and-control-flow.md)
9. [Pattern Matching](guide/en/09-pattern-matching.md)
10. [Functions and Methods](guide/en/10-functions-and-methods.md)
11. [Defer and Resource Cleanup](guide/en/11-defer.md)
12. [Errors and pcall](guide/en/12-errors.md)
13. [Fibers](guide/en/13-fibers.md)
14. [Modules](guide/en/14-modules.md)
15. [Library Search Path and Configuration](guide/en/15-library-search-path.md)
16. [Prelude and Standard Library](guide/en/16-prelude-and-stdlib.md)
17. [Command-Line Tools and Sandboxing](guide/en/17-cli-and-sandbox.md)
18. [Garbage Collection](guide/en/18-garbage-collection.md)
19. [Embedding Elara in C and C++](guide/en/19-embedding.md)
20. [Putting It Together](guide/en/20-putting-it-together.md)

## Guide Conventions

- English chapters live under `guide/en/`; Brazilian Portuguese chapters live under `guide/pt/` with identical, language-neutral file names, headings, and code examples
- Code blocks use `ela` syntax highlighting for `.ela` source files, `bash` for shell commands, and `c` for host code
- Output shown after `print(...)` calls appears as comments or in an output block
- Indexes are 0-based unless a chapter says otherwise

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
