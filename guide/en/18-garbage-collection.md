# Garbage Collection

Elara manages memory automatically with an incremental tri-color mark-and-sweep garbage collector. You allocate strings, arrays, tables, closures, fibers, tuples, and structs normally; objects that become unreachable are reclaimed without a stop-the-world pause.

## Automatic collection

The collector is incremental: it pauses briefly, marks reachable objects, handles weak tables atomically, and sweeps unreachable objects in small steps interleaved with script execution. A `pause_budget_us` (default 500 µs) limits how long each incremental step may run, which keeps frame times predictable for game loops and servers.

Roots include:

- the current and root fibers and their stacks and frames
- open upvalues and pending defer entries
- the module cache and intrinsic module tables
- errors in progress and trace source strings
- runtime type descriptors and active compiler roots
- host-registered roots (`elara_gc_push_root`)

Memory accounting covers every GC object and its auxiliary buffers (array data, table entries, fiber stacks, bytecode constant pools) and is exposed through `sys.mem_used()` and `gc.bytes_used()`.

## Weak tables

A table whose metatable has a string `__mode` field is a **weak table**:

| `__mode` | Weak part |
| --- | --- |
| `"k"` | Keys are weak; values stay strongly reachable while the table is reachable |
| `"v"` | Values are weak; keys stay |
| `"kv"` | Both keys and values are weak |

During the atomic phase of a collection cycle, entries whose weak key or value is otherwise unreachable are removed from the table (and the table version is bumped). A non-string `__mode` or any other string value leaves the table fully strong.

Weak tables are ideal for caches: values disappear automatically when nothing else uses them.

```ela
let cache = {}
table.set_metatable(cache, { __mode: "v" })

let pinned = { label: "pinned" }
cache["pinned"] = pinned

fn store(target) {
    let ephemeral = { label: "ephemeral" }
    target["ephemeral"] = ephemeral
}
store(cache)

gc.collect()
print("pinned" in cache, "ephemeral" in cache, gc.bytes_used() > 0)
```

```text
true	false	true
```

Notice that `pinned` survives because a live variable still references it, while `ephemeral` was reachable only through the weak table and was collected.

There is no ephemeron fixpoint in 1.0: `"k"` and `"kv"` treat keys and values as independent weak references.

## Explicit control with `gc`

| Function | Behavior |
| --- | --- |
| `gc.collect()` | Runs a complete cycle immediately (ignores the pause budget); returns `nil` |
| `gc.step(budget_us?)` | Advances the collector for at most `budget_us` microseconds (default: current pause budget); returns `true` while a cycle is in progress, `false` when the collector returns to `Pause` |
| `gc.bytes_used()` | Current heap bytes allocated as an `int` |
| `gc.pause_budget()` | Current pause budget in microseconds |
| `gc.set_pause_budget(us)` | Sets the pause budget; `us <= 0` raises `gc.set_pause_budget expects a positive integer` |

`gc.collect()` and `gc.step()` never raise catchable script errors and never start a nested cycle. Because a collection cycle may already be in progress, `gc.step()` continues the current cycle.

```ela
let before = gc.bytes_used()
let scratch = []
for i in 0..100 {
    scratch[#scratch] = i
}
gc.collect()
let after = gc.bytes_used()
print(after <= before + 4096, gc.pause_budget() > 0)
```

## Finalizers and host memory

Script values have no user-defined finalizers. Host `userdata` objects can provide a `finalize` callback in `elara_UserdataDesc`:

- The finalizer runs once before the object's memory is freed during sweep
- It receives the host payload and size and must not resurrect the object (references become invalid)
- For cleanup in scripts, prefer `defer` — finalizer timing depends on when a collection cycle happens

Objects allocated through the host allocator (`elara_Config.alloc_fn`) are accounted in the same heap ceiling and freed through the same allocator.

## Memory limits and out-of-memory

`mem_limit_bytes` (or `--mem-limit` on the CLI) sets a hard ceiling:

1. An allocation that would exceed the ceiling triggers one emergency full GC, ignoring the pause budget
2. If enough memory is freed, the allocation proceeds
3. Otherwise the allocation fails and the VM raises `ErrOom` (`Out of memory`)

`ErrOom` is non-catchable by `pcall`, skips defer hooks, unwinds frames and upvalues, and surfaces to the host boundary. The state remains usable for later calls. `elara_set_mem_limit` lowers the limit immediately for new allocations, but does not fail if the heap is already above the new limit.

## Performance tips

- Reuse tables and arrays instead of allocating per iteration in hot loops
- Use weak tables (`__mode: "v"`) for memoization caches so unused entries self-evict
- Use `defer` for deterministic cleanup instead of depending on GC timing or finalizers
- Tune `gc.set_pause_budget` for latency-sensitive hosts; lower values spread work into smaller steps
- Call `gc.collect()` at safe points (between frames/requests) if you want predictable memory before measurements

## Common mistakes

- **Keeping objects alive by accident** — global/module tables and closures retain references until the binding or closure is dropped.
- **Expecting prompt collection** — `gc.collect()` collects now; normal execution collects incrementally on allocation thresholds.
- **Using weak tables with non-string `__mode`** — the table stays fully strong; use exactly `"k"`, `"v"`, or `"kv"`.
- **Assuming `gc.step()` always finishes collection** — it advances only within the budget and returns `true` while more work remains.
- **Catching OOM with `pcall`** — memory-limit errors are non-catchable termination events.
