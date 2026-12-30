# Putting It Together

This final chapter builds a small ledger tool that combines the pieces covered in the guide: modules, nominal types, pattern matching, arrays, tables, closures, type annotations, `defer`, the CLI, and ahead-of-time compilation.

## What we will build

The project has two files:

- `lib/ledger.ela` — a module that defines `Entry` and `Command` types and parses/describes commands
- `tracker.ela` — the script that applies commands to an in-memory ledger and prints a report

Create this directory layout:

```text
ledger-demo/
├── tracker.ela
└── lib/
    └── ledger.ela
```

## The ledger module

Create `lib/ledger.ela`:

```ela
export type Entry = struct {
    label: string,
    cents: int,
}

export type Command = enum {
    Add(label: string, cents: int),
    Total,
    Unknown(text: string),
}

export fn parse(args: array) -> Command {
    if #args == 0 {
        return Command.Total
    }
    let verb = args[0]
    if verb == "add" and #args >= 3 {
        let cents = tonumber(args[2])
        if cents != nil {
            return Command.Add(args[1], cents)
        }
    }
    return Command.Unknown(verb)
}

export fn describe(command: Command) -> string {
    return match command {
        Command.Add(label, cents) => "add {label} ({cents})",
        Command.Total => "total",
        Command.Unknown(text) => "unknown: {text}",
        _ => "?",
    }
}
```

What this module demonstrates:

- `export type` exposes nominal types together with their values
- `parse` takes a 0-based array of strings and returns an enum variant
- `tonumber` returns `nil` on malformed input, so invalid amounts become `Command.Unknown`
- `describe` uses `match` with positional and unit enum patterns
- Private helpers stay private; only the exported surface is visible to importers

## The tracker script

Create `tracker.ela`:

```ela
import { Entry, Command, describe, parse } from "lib/ledger"

let note = fn(text: string) { return "ledger: " + text }

fn apply(command: Command, entries: array, state: table) {
    match command {
        Command.Add(label, cents) => {
            entries[#entries] = Entry { label: label, cents: cents }
            state.total += cents
            let id = state.next_id
            state.next_id += 1
            print("#{id} {describe(command)}")
        },
        Command.Total => {
            print("entries: {#entries}, total: {state.total}, next id: {state.next_id}")
        },
        Command.Unknown(text) => {
            print(note("unknown command: " + text))
        },
        _ => {
            print("unreachable")
        },
    }
}

defer { print("ledger closed") }

let entries = []
let state = { total: 0, next_id: 1 }
let commands = [
    parse(["add", "coffee", "450"]),
    parse(["frobnicate"]),
    parse(["add", "tea", "250"]),
    parse([]),
]

for command in commands {
    apply(command, entries, state)
}
```

What the script demonstrates:

- Named imports pull values **and** types from the module
- `note` is an anonymous closure; `apply` is a typed function
- The `Entry` array stores values, while the `state` table keeps mutable counters
- Compound assignment updates table fields in place (`state.total += cents`)
- `match` handles every command variant, with a fallback arm
- `defer` runs at module exit and prints the closing message

## Running the project

Run the script from the `ledger-demo` directory:

```bash
elara --lib . tracker.ela
```

```text
#1 add coffee (450)
ledger: unknown command: frobnicate
#2 add tea (250)
entries: 2, total: 700, next id: 3
ledger closed
```

The `--lib .` flag adds the current directory to the module search path; `lib/ledger` resolves from `lib/ledger.ela`.

## Compiling ahead of time

Compile the script and the imported module interfaces to verified `.elac` bytecode:

```bash
elarac --lib . -o tracker.elac tracker.ela
elara --lib . tracker.elac
```

```text
#1 add coffee (450)
ledger: unknown command: frobnicate
#2 add tea (250)
entries: 2, total: 700, next id: 3
ledger closed
```

The output is identical to running the source. Use `elarac --strip` to drop debug names, `--check` to verify without writing, and `--disasm` to inspect the prototype disassembly.

## Running under a sandbox

Combine limits with the sandbox profile for untrusted scripts:

```bash
elara --sandbox --gas 1000000 --mem-limit 8388608 --lib . tracker.ela
```

Under `--sandbox`, filesystem module loading is disabled (`SYS_ENV` is clear), so a self-contained script should avoid filesystem imports or be compiled into a single chunk — the CLI `--lib` search itself is skipped for `.ela` reads. Intrinsic modules that do not require capabilities (`fiber`, `gc`, `sys` telemetry) remain available.

## How the pieces fit

| Feature | Where it appears |
| --- | --- |
| Modules and exports | `lib/ledger.ela`, `import { ... } from "lib/ledger"` |
| Nominal types | `Entry` struct, `Command` enum |
| Type annotations | `parse(args: array) -> Command`, `apply(...)` |
| Pattern matching | `match command { ... }` in `describe` and `apply` |
| Closures | `note = fn(text) { ... }` |
| Arrays and tables | `entries` array, `state` table |
| `defer` | `defer { print("ledger closed") }` |
| CLI and AOT | `elara`, `elarac --lib . -o tracker.elac` |

## Ideas to extend

- Add a `Remove(label)` variant to `Command` and keep totals consistent
- Use a fiber to stream commands lazily instead of building the whole `commands` array
- Wrap `parse` calls in `pcall` if reading text from an external source
- Add `assert` checks in the module to lock down expected behavior
- Expose the ledger to a C host through the C FFI API (see [Embedding Elara in C and C++](19-embedding.md))

You now have the full picture: syntax, values, collections, types, patterns, functions, cleanup, errors, fibers, modules, the toolchain, the runtime, and embedding. Happy scripting!
