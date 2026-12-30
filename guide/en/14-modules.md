# Modules

A module is a single `.ela` source file or `.elac` bytecode file. Every module runs in its own top-level lexical scope: top-level `let`, `var`, `const`, `fn`, and `type` declarations are private unless explicitly exported. There is no shared global table.

## Exporting values and types

Exports can be declared inline or with an export list:

```ela
export const SCALE = 3

export type Point = struct { x: int, y: int }

fn Point:sum() -> int {
    return self.x + self.y
}

export fn scale_value(x: int) -> int {
    return x * SCALE
}

export fn make_point(x: int, y: int) -> Point {
    return Point { x: x, y: y }
}
```

Export rules:

- `export let x = ...`, `export const`, `export fn`, and `export type` declare and export a name
- `export { a, b }` exports existing module-level value bindings by name
- `export var` is rejected (`Cannot export mutable binding '<name>'`) — export an immutable value or a function instead
- Exporting an unknown binding reports `Unknown binding '<name>'`
- Exporting a type in a name list reports `Cannot export type '<name>' in a name list; use 'export type'`
- Duplicate export names report `Duplicate export '<name>'`
- Exported `let` values are snapshots taken when the module finishes; they are not live-updated later
- A module's exports table is frozen after the module finishes (`Cannot modify frozen table`)
- `export` is only allowed at module top level (`export is only allowed at module top level`)

## Importing modules

Use namespace imports when you want everything under one name, or named imports to pull specific values and types into scope:

```ela
import { SCALE, scale_value, Point, make_point } from "lib/math_ext"
import "lib/math_ext" as math_ext

print(SCALE, scale_value(4))
let p: Point = make_point(2, 5)
print(p:sum(), math_ext.SCALE, table.is_frozen(math_ext))
```

```text
3	12
7	3	true
```

Import forms:

- `import "spec" as ns` binds `ns` to the module's frozen exports table
- `import "spec"` infers the alias from the last path segment with a trailing `.ela`/`.elac` stripped (`"vec/geom"` → `geom`). If that is not a valid identifier, compilation fails with `Cannot infer alias for import '<spec>'; use 'as'`
- `import { a, b as c } from "spec"` binds each name in the current module scope
- Named imports can import **values** (bound as runtime values) and **types** (bound in the type namespace, usable in annotations, patterns, and constructors)
- A missing export reports `Module '<key>' has no export '<name>'`
- Duplicate names in one import list report `Duplicate import '<name>'`
- `import` is only allowed at module top level (`import is only allowed at module top level`)
- `import` specifiers are compile-time string literals; computed names are not supported

Imports are hoisted as dependency loads and execute in source order before module initialization. Function and type declarations inside the imported module are also hoisted.

## Module caching and identity

- A module executes at most once per VM state
- Subsequent imports of the same logical name return the same frozen exports table (singleton)
- `import "vec/geom"` and a relative import that normalizes to `vec/geom` share the same cache entry
- Namespace imports and named imports of the same module see the same table
- Top-level `return` in a module is rejected (`return outside function`); a module always returns its exports table

## Circular dependencies

If module A imports B while B imports A, loading fails with:

```text
Circular module dependency detected: '<key>'
```

Break cycles by moving shared declarations into a third module or by passing values through functions instead of module initialization.

## Intrinsic modules

The standard library modules are intrinsic: `math`, `string`, `array`, `table`, `bit`, `sys`, `fiber`, and `gc`. They are auto-bound in the prelude, win over files and native modules, and their names cannot be replaced.

Importing a capability-gated intrinsic under `--sandbox` when its capability is disabled fails with:

```text
Module '<key>' is disabled by sandbox capabilities
```

See [Prelude and Standard Library](16-prelude-and-stdlib.md) for the module contents and [Sandbox and Resource Limits](17-cli-and-sandbox.md) for capabilities.

## Module layout tips

- Use one subsystem per file under a `lib/` directory (`lib/geometry.ela`, `lib/vec/init.ela`)
- Export only the public surface; keep helpers private
- Prefer named imports for values you use often and namespace imports to avoid collisions
- Remember module exports are immutable; use functions that return objects or values instead of exporting mutable tables
- Avoid load-time side effects that depend on import order

## Common mistakes

- **Trying to export `var`** — exports are immutable; export `let`/`const`/`fn` or a getter function.
- **Importing a type with `as` in a name list** — `import { Point } from "lib/geom"` works; `Point` is both a type export and is bound in the type namespace.
- **Expecting private top-level variables to be visible** — they are module-local; use `export` explicitly.
- **Modifying an imported module table** — exports tables are frozen.
- **Creating circular imports** — cycles fail with `Circular module dependency detected`.
