# Command-Line Tools and Sandboxing

Elara ships two binaries:

- `elara` — runs `.ela` source files or `.elac` bytecode, evaluates inline code, and starts the interactive REPL when given no script
- `elarac` — compiles one `.ela` module ahead of time into a verified `.elac` file

Both tools share the same deterministic sandbox options: instruction gas, a hard memory ceiling, and capability bits.

## The `elara` runner

```text
usage: elara [options] [script.ela|script.elac] [args...]
options:
  -e <code>           evaluate inline module code and exit
  --gas <N>           set instruction gas limit
  --mem-limit <N>     set heap memory limit in bytes
  --sandbox           disable SYS_ENV and NATIVE capabilities
  --lib <dir>         add a module search directory (repeatable)
  --disasm            print module disassembly before execution
  --version, -v       print version and exit
  --help, -h          print help and exit
```

Options are parsed before the script path; `--` ends option parsing so a script name starting with `-` can be passed.

```bash
./target/release/elara script.ela
./target/release/elara script.ela arg1 arg2
./target/release/elara -e 'print("hello")'
./target/release/elara --sandbox --gas 100000 --mem-limit 8388608 script.ela
./target/release/elara --lib demos demos/08_modules_and_aot.ela
./target/release/elara --disasm script.ela
```

- `sys.args` is the frozen array of arguments after the script path; it is empty with `-e` and in the REPL
- The search path order and `elara.ini` handling are described in [Library Search Path and Configuration](15-library-search-path.md)
- `--version` prints `Elara 1.0.0`

## Inline code and the REPL

`-e <code>` evaluates the string as a module chunk with anchor `.` and exits. It cannot be combined with a script path (exit code 2).

Running `elara` with no script and no `-e` starts the REPL:

```text
$ ./target/release/elara
elara> 1 + 2
3
elara> :quit
```

- Primary prompt `elara> `; continuation prompt `....> ` while braces, parentheses, brackets, or trailing operators expect more input
- `:help` prints REPL help; `:quit` or Ctrl-D exits with code 0
- Each submission is compiled as a fresh module chunk against the same VM state
- **Top-level bindings do not persist across submissions** — put multi-statement definitions in one submission or in a file
- If a submission is exactly one expression statement, its value is printed through `tostring`
- Module cache, GC heap, capabilities, remaining gas, and memory limits persist between submissions
- Runtime and compile errors print `line:col: message` to stderr and the REPL continues
- `--gas`, `--mem-limit`, `--sandbox`, and `--lib` apply to the REPL; gas is not reset between submissions

## Compiling with `elarac`

```text
usage: elarac [-o <out.elac>] [--strip] [--check] [--disasm] [--lib <dir>]... <input.ela>
```

```bash
./target/release/elarac script.ela                 # writes script.elac
./target/release/elarac -o build/app.elac app.ela
./target/release/elarac --strip app.ela            # strip debug names and line info
./target/release/elarac --check app.ela            # compile and verify, write nothing
./target/release/elarac --disasm app.ela           # print disassembly
./target/release/elarac --lib demos demos/08_modules_and_aot.ela
```

- Compiles exactly one `.ela` module per invocation; never executes module code
- Output is written only when compilation and the static verifier succeed
- Without `-o`, the output path replaces a trailing `.ela` with `.elac`
- `elarac` does **not** read `elara.ini` or `ELARA_PATH`; it resolves imported interfaces through the input file's directory, `.`, and any `--lib` flags
- Compilation/module/verify errors print `input.ela:line:col: message` and exit 1; usage/I/O errors exit 2

## Bytecode and disassembly

`.elac` files are self-contained bytecode containers:

- A 32-byte header holds magic bytes, format version (`0x01.0x00`), endianness, pointer width, flags, payload length, and a CRC32C checksum
- The payload holds the type table, module interface, prototype tree, and line metadata
- Loading verifies the header, checksum, structure, indices, constants, control flow, and type tables before executing anything
- `--strip` removes debug names and line information; stripped bytecode reports line `0`

`--disasm` works in both tools and prints one section per prototype:

```text
-- <name> (<source>) params=<n> max_stack=<n> upvals=<n>
pc  line  MNEMONIC operands
```

Compiled `.elac` files can be run with `elara` exactly like source files.

## Diagnostics and exit codes

- Compile errors: `<source>:<line>:<col>: <message>`
- Runtime errors: `<source>:<line>:<col>: <message>` followed by up to 64 frames `  at <fn> (<source>:<line>)`
- Usage errors: `elara: <message>` or `elarac: <message>` plus the usage text
- Exit codes: `0` success; `1` compile/runtime/verify/module/type/gas/OOM error; `2` usage, I/O, or invalid option value
- A root-fiber yield at top level prints `script yielded at top level` and exits 1

## Sandboxing and resource limits

### Instruction gas

`--gas <N>` sets a deterministic instruction budget (`0` means unlimited). Gas is charged on backward jumps, loop iteration steps, calls, tail calls, protected calls, and array-call forms. Exhaustion stops execution immediately with `Execution gas limit exhausted`.

### Memory ceiling

`--mem-limit <N>` sets a hard heap ceiling in bytes (`0` means unlimited). Requests over the ceiling trigger one emergency full GC; if memory is still insufficient, execution stops with `Out of memory`.

### Non-catchable limits

`ErrGas` and `ErrOom` are **not** catchable by `pcall`, skip `defer` hooks, unwind frames and upvalues, and surface at the host boundary. The state stays usable after the error.

### Capabilities

Capability bits gate whole features and modules:

| Bit | Constant | Gates |
| --- | --- | --- |
| `1 << 0` | `ELARA_CAP_MATH` | `math` module |
| `1 << 1` | `ELARA_CAP_STRING` | `string` module |
| `1 << 2` | `ELARA_CAP_TABLE` | `array` and `table` modules |
| `1 << 3` | `ELARA_CAP_BIT` | `bit` module |
| `1 << 4` | `ELARA_CAP_SYS_ENV` | `sys.env`, `sys.args`, and filesystem `.ela`/`.elac` reads |
| `1 << 5` | `ELARA_CAP_STDIO` | `print` |
| `1 << 6` | `ELARA_CAP_NATIVE` | Opening `.so` modules from the search path |

Profiles:

- `elara` default: all capabilities
- `elara --sandbox`: `ELARA_CAP_SAFE_DEFAULT | ELARA_CAP_STDIO` (no `SYS_ENV`, no `NATIVE`)
- Embedded default (`elara_default_config()`): `ELARA_CAP_SAFE_DEFAULT | ELARA_CAP_STDIO | ELARA_CAP_SYS_ENV` (no `NATIVE`)

`fiber`, `gc`, and the `sys` telemetry functions (`clock_ns`, `mem_used`, `gas_remaining`, `version`) have no capability bit and are always available.

Capability errors are explicit for intrinsics and prelude functions, but disabled filesystem/native candidates are skipped like missing files:

| Access with bit clear | Error |
| --- | --- |
| `math`, `string`, `array`, `table`, `bit` module | `Module '<key>' is disabled by sandbox capabilities` |
| `print` | `print is disabled by sandbox capabilities` |
| `sys.env` / `sys.args` | `sys.env requires ELARA_CAP_SYS_ENV` / `sys.args requires ELARA_CAP_SYS_ENV` |
| `.ela`/`.elac` file candidate | skipped; `Module not found: '<key>'` if nothing else resolves |
| `.so` candidate | skipped; `Module not found: '<key>'` if nothing else resolves |

Path traversal, absolute paths, backslashes, and NUL bytes in module specifiers are rejected before any filesystem access.

### A safe untrusted-script command

```bash
./target/release/elara --sandbox --gas 100000 --mem-limit 8388608 untrusted.ela
```

This disables environment variables, script arguments, filesystem module reads, native libraries, and external native modules while allowing `print` and the math/string/array/table/bit modules.

## Common mistakes

- **Expecting REPL bindings to persist** — each submission is a fresh module chunk; VM state (module cache, GC, limits) persists, but top-level variables do not.
- **Combining `-e` with a script path** — this is a usage error (exit code 2).
- **Assuming `--mem-limit` is kilobytes** — the value is bytes.
- **Trying to catch gas exhaustion with `pcall`** — limit errors are non-catchable.
- **Running an untrusted script with `--sandbox` and expecting filesystem imports to work** — `SYS_ENV` is cleared, so `.ela`/`.elac` filesystem candidates are skipped.
