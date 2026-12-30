# Library Search Path and Configuration

When a script runs `import "lib/math_ext"`, the VM needs to find the module. Elara resolves module specifiers through a deterministic search path built by the CLI, plus optional `elara.ini` files and environment variables.

## Logical names and specifiers

After unescaping the string literal, a specifier is classified in this order:

1. **Rejected** with `Module path traversal rejected` when it is empty, contains a backslash, or — for a logical name — has a `.` or `..` segment
2. **Rejected** with `Module path is absolute: '<spec>'` when it starts with `/`
3. **Rejected** with `Invalid module specifier` when it contains a NUL byte
4. **Relative** when it starts with `./` or `../`; resolved against the importing module's load frame
5. **Logical** otherwise; a single trailing `.ela` or `.elac` is stripped (`vec/geom.ela` → `vec/geom`)

The normalized logical name is the cache key. `import "vec/geom"` and a relative import that normalizes to `vec/geom` hit the same cached module.

### Relative imports

Relative imports (`./helper`, `../shared/util`) resolve against the directory of the module that contains the `import`, then become a logical name. Escaping above the search root is rejected with `Module path traversal rejected`. A relative import from a module loaded without a file anchor (for example, from `-e` or a host byte loader with no anchor) reports `Relative import requires a file anchor`.

## Search order

The `elara` CLI builds the search directory list in this order:

1. The entry script's parent directory (`-e` and the REPL use `.`)
2. `.` (if not already listed)
3. Each `--lib <dir>` flag, in command-line order (repeatable)
4. Each `lib_path` entry in the local `elara.ini`, in file order
5. `ELARA_PATH`, split on `:`, empty segments dropped, in order
6. Each `lib_path` entry in the system `elara.ini`, in file order

The first existing candidate wins, so project libraries shadow system libraries.

Within each search directory, a logical name `a/b` tries candidates in this order:

```text
{dir}/a/b.elac
{dir}/a/b.ela
{dir}/a/b/init.elac
{dir}/a/b/init.ela
{dir}/a/b.so        (only when ELARA_CAP_NATIVE is enabled)
```

An unsuffixed `{dir}/a/b` is never a candidate. A directory without an `init` file is not itself a module, but its children are reachable (`vec/geom` loads `vec/geom.ela`).

When every candidate is missing or skipped, the error is:

```text
Module not found: '<key>'
```

## `elara.ini`

Two optional files influence the CLI search path. Both are named `elara.ini`:

- **Local**: `elara.ini` in the entry anchor directory (the script's parent directory, or `.` for the REPL and `-e`)
- **System**: `/etc/elara/elara.ini` by default. `ELARA_SYS_INI=/path/to/file` replaces it; `ELARA_SYS_INI=""` skips it entirely

The format is a small flat file of `lib_path` directives:

```ini
; /proj/game/elara.ini
lib_path = libs
lib_path = /opt/elara-libs
```

- Blank lines are ignored
- Lines whose first non-whitespace character is `;` or `#` are comments
- `lib_path` is the only directive; `lib_path=libs` and `lib_path = libs` are equivalent
- Values are split into one search directory per directive; the key is repeatable
- A relative value resolves against the directory of the ini file that was opened (`libs` in `/proj/elara.ini` → `/proj/libs`)
- Directories do not need to exist when recorded; a missing directory contributes nothing at import time
- An empty value, a line without `=`, an unknown key, or a `[section]` header is a syntax error that stops the CLI before the script runs, naming the file and 1-based line

`elara.ini` can only configure `lib_path`; it cannot change gas, memory, capabilities, or `ELARA_PATH`.

## Environment variables

- `ELARA_PATH` — colon-separated list of extra search directories for the `elara` CLI
- `ELARA_SYS_INI` — path to an alternative system `elara.ini`; empty string disables the system file

`elarac` does **not** read `elara.ini` or `ELARA_PATH`: it resolves imported interfaces using the input file's directory, `.`, and any `--lib` flags.

## `--lib` and sandbox behavior

Add a library directory for one run with `--lib`:

```bash
./target/release/elara --lib demos demos/08_modules_and_aot.ela
./target/release/elarac --lib demos demos/08_modules_and_aot.ela
```

Under `--sandbox` (capability `ELARA_CAP_SYS_ENV` and `ELARA_CAP_NATIVE` are clear):

- `.ela` and `.elac` filesystem candidates are invisible (skipped)
- `.so` candidates are invisible (skipped)
- Intrinsic modules still work according to their own capability bits
- The final error for a missing module is `Module not found: '<key>'`, not a capability error

Host-registered native modules and host byte loaders are not gated by capabilities (see [Embedding Elara in C and C++](19-embedding.md)).

## Troubleshooting imports

| Symptom | Likely cause |
| --- | --- |
| `Module not found: 'foo'` | No candidate in the search path, or `.ela` reads disabled by capabilities |
| `Module path traversal rejected` | `..` escaped the root, backslash, or empty specifier |
| `Module path is absolute: '/x'` | Absolute filesystem path used instead of a logical name |
| `Relative import requires a file anchor` | Relative import from a module without a file anchor |
| `Module 'math' is disabled by sandbox capabilities` | Intrinsic module blocked by capability bits |
| `Module 'foo' has no export 'bar'` | Named import of a non-existent export |
| CLI stops before running with an `elara.ini` error | Syntax error in the ini file; fix the reported file and line |

## Host equivalent

Embedders reproduce the same search behavior with `elara_add_module_search_dir(state, dir)` and `elara_set_module_anchor(state, dir)`, and can supply modules without files using `elara_set_module_loader` or `elara_register_native_module`. See [Embedding Elara in C and C++](19-embedding.md).
