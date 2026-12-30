# Embedding Elara in C and C++

Elara is designed to be embedded in C99 and C++ hosts. The public boundary is the header `elara/include/elara.h` plus `libelara.a` (static) or `libelara.so` (shared). Hosts should include only the header and link against the library; internal Rust APIs are not part of the contract.

## Linking and ABI check

Compile C99 hosts with the header and link the static archive (Linux needs `-lm -lpthread -ldl`), or link the shared library:

```bash
cc -std=c99 -Wall -Wextra -Werror -Ielara/include host.c target/release/libelara.a -lm -lpthread -ldl -o host
cc -std=c99 -Wall -Wextra -Werror -Ielara/include host.c -Ltarget/release -lealara -Wl,-rpath,target/release -o host
cc -shared -fPIC -Ielara/include native_lib.c -o native_lib.so
```

The header is C99-compatible and guarded for C++. Check the ABI version at startup:

```c
#include "elara.h"

if (elara_abi_version() != ELARA_API_VERSION) {
    fprintf(stderr, "Elara ABI version mismatch\n");
    return 1;
}
```

Hosts that load `.so` native modules from the search path must export `elara_*` symbols (`-Wl,--export-dynamic`) or link `libelara.so`; otherwise register native modules with `elara_register_native_module` instead.

## Lifecycle and configuration

`elara_default_config()` returns a default configuration:

- default allocator (`malloc`/`realloc`/`free`)
- `gas_limit = 0` and `mem_limit_bytes = 0` (unlimited)
- `pause_budget_us = 500`
- `capabilities = ELARA_CAP_SAFE_DEFAULT | ELARA_CAP_STDIO | ELARA_CAP_SYS_ENV` (native loading disabled)
- deterministic `hash_seed`

Override only what you need, then open and close the state:

```c
elara_Config config = elara_default_config();
config.capabilities = ELARA_CAP_SAFE_DEFAULT | ELARA_CAP_STDIO;
config.gas_limit = 1000000;
config.mem_limit_bytes = 8u * 1024u * 1024u;

elara_State* S = elara_open_with_config(&config);
if (S == NULL) {
    return 1;
}

/* use S */

elara_close(S);
```

`elara_open()` uses the default configuration. `elara_close` releases the heap, module cache, host hooks, and retained native library handles. Limits can be adjusted at runtime with `elara_set_gas_limit`, `elara_get_gas_remaining`, `elara_set_mem_limit`, and `elara_get_bytes_allocated`.

## Working with values

`elara_Value` is an opaque 64-bit handle. Constructors and inspectors cover every runtime type:

```c
elara_Value nil = elara_val_nil();
elara_Value flag = elara_val_bool(true);
elara_Value count = elara_val_int(S, 42);
elara_Value pi = elara_val_float(3.5);
elara_Value text = elara_val_string(S, "hello", 5);

bool ok = false;
int64_t parsed = elara_to_int(S, count, &ok);
size_t length = 0;
const char* bytes = elara_to_string(S, text, &length);
```

- `elara_to_string` returns a pointer valid only until the next state allocation or collection — copy the bytes if you keep them
- Type checks include `elara_type_name`, `elara_is_nil`, `elara_is_bool`, `elara_is_int`, `elara_is_float`, `elara_is_number`, `elara_is_string`, `elara_is_array`, `elara_is_table`, `elara_is_struct`, `elara_is_enum`, `elara_is_tuple`, `elara_is_function`, `elara_is_fiber`, and `elara_is_userdata`
- Containers use `elara_new_array`, `elara_array_push`, `elara_array_len`, `elara_array_get`, `elara_new_table`, `elara_table_set`, and `elara_table_get`
- Invalid table keys or wrong types return an `elara_Status` error

## Calling script and native functions from C

`elara_eval(S, name, source, &exports)` compiles and runs a source chunk and returns its exports table. `elara_call(S, callable, args, num_args, &result)` invokes a function or closure with explicit arguments.

```c
elara_Value exports = elara_val_nil();
elara_Status status = elara_eval(
    S,
    "host_module",
    "export fn compute(a: int) -> int { return a + 4 }\n",
    &exports
);
elara_Value compute_key = elara_val_string(S, "compute", 7);
elara_Value compute = elara_val_nil();
elara_table_get(S, exports, compute_key, &compute);

elara_Value argument = elara_val_int(S, 8);
elara_Value result = elara_val_nil();
status = elara_call(S, compute, &argument, 1, &result);
```

Native functions are `elara_NativeFn` callbacks. Arguments are **0-based** through `elara_argc` and `elara_arg`; set the return value with `elara_return` and signal errors with `elara_set_error` plus a status return:

```c
static elara_Status host_add(elara_State* S, elara_CallContext* ctx) {
    if (elara_argc(ctx) != 2) {
        elara_Value message = elara_val_string(S, "add expects 2 arguments", 24);
        elara_set_error(S, message);
        return ELARA_ERR_TYPE;
    }
    bool left_ok = false;
    bool right_ok = false;
    int64_t left = elara_to_int(S, elara_arg(ctx, 0), &left_ok);
    int64_t right = elara_to_int(S, elara_arg(ctx, 1), &right_ok);
    if (!left_ok || !right_ok) {
        return ELARA_ERR_TYPE;
    }
    elara_return(ctx, elara_val_int(S, left + right));
    return ELARA_OK;
}
```

Publish the function by creating a native value (`elara_val_native_fn`) or a native module exports table.

## Userdata, finalizers, and trace hooks

`elara_new_userdata(S, size, &desc, &out_value)` allocates a typed host payload:

- `type_name` is a host-owned string
- `type_tag` identifies the type for `elara_check_userdata(S, value, expected_tag)`
- `finalize(S, data, size)` runs once before the object is freed
- `trace(S, data)` lets the host mark child values with `elara_gc_mark`

```c
elara_UserdataDesc desc = { "HostToken", 0x51u, NULL, NULL };
elara_Value token = elara_val_nil();
void* payload = elara_new_userdata(S, 16, &desc, &token);
```

`elara_check_userdata` validates the tag and returns the payload or `NULL`; `elara_userdata` returns the payload without tag validation. Payloads are owned by the state and must not be freed by the host. Finalizers must not resurrect the object.

## GC roots and limits

Values kept only in C locals are invisible to the collector. Push them as roots while they must stay alive:

```c
elara_gc_push_root(S, table);
elara_gc_collect(S);
/* table is still alive */
elara_gc_pop_roots(S, 1);
```

Host GC control: `elara_gc_collect`, `elara_gc_step`, `elara_set_pause_budget`, `elara_get_pause_budget`. The collector also traces active frames, open upvalues, module cache values, errors, fibers, userdata children registered by trace callbacks, and pushed host roots.

## Modules and native libraries

- `elara_add_module_search_dir(S, dir)` appends a search directory
- `elara_set_module_anchor(S, dir)` sets the entry directory used to resolve relative imports
- `elara_set_module_loader(S, loader, ud)` installs a callback that can supply `.ela` source bytes or `.elac` bytecode for a normalized logical name
- `elara_register_native_module(S, name, open, ud)` registers an opener that returns an exports table; it loads **even when `ELARA_CAP_NATIVE` is cleared**
- `elara_set_args(S, argc, argv)` populates the frozen `sys.args` array

Module resolution checks, in order: module cache, intrinsic modules, host native registry, host byte loader, then filesystem search directories. Intrinsic module names always win.

`elara_open_lib` is the entry point of a `.so` library:

```c
elara_Status elara_open_lib(elara_State* S, elara_Value* out_exports) {
    elara_Value table = elara_new_table(S);
    /* populate table with native functions, constants, and nested tables */
    *out_exports = table;
    return ELARA_OK;
}
```

A `.so` library is loaded only when `ELARA_CAP_NATIVE` is enabled. Summarized `.ela` module contracts are also possible through the host byte loader.

## Fibers from the host

- `elara_current_fiber(S)` returns the active fiber handle
- `elara_resume(S, fiber, args, num_args, &result)` resumes a suspended fiber
- A root fiber that executes `yield` makes `elara_eval`/`elara_call` return `ELARA_YIELD`; resume it with `elara_resume`

## Errors, traces, and debugging

- On any non-OK status inspect `elara_last_error(S)` and `elara_last_status(S)`
- `elara_get_trace(S, entries, capacity)` fills up to 64 `elara_TraceEntry` records with source, function, line, program counter, native flag, and omitted tail calls
- `elara_set_hook(S, fn, ud, mask, count_interval)` registers a debug hook with `ELARA_HOOK_CALL`, `ELARA_HOOK_RET`, `ELARA_HOOK_LINE`, and `ELARA_HOOK_COUNT`
- `elara_debug_get_frame`, `elara_debug_get_local`, and `elara_debug_set_local` inspect the active call stack
- `elara_set_profiler(S, enabled)` toggles profiling; `elara_get_dap_snapshot(S, &buf, &len)` returns a JSON snapshot for debugger integration

```c
static void on_debug(elara_State* S, const elara_DebugEvent* ev, void* ud) {
    (void)S;
    (void)ud;
    if (ev->event == ELARA_HOOK_LINE) {
        fprintf(stderr, "line %u in %s\n", ev->line, ev->fn_name);
    }
}

elara_set_hook(S, on_debug, NULL, ELARA_HOOK_LINE | ELARA_HOOK_CALL, 0);
```

Keep hook callbacks fast and avoid holding borrowed values across calls.

## Reentrancy and boundary rules

- Native callbacks may re-enter the engine with `elara_eval`, `elara_call`, and `elara_resume`; the VM saves and restores the active fiber and frames
- A script cannot `yield` across a C callback boundary: the error is `Cannot yield across C-FFI call boundary`
- Errors raised with `elara_set_error` + an error status are catchable by `pcall` (for catchable statuses) without unwinding the C stack
- Limit changes propagate back to the active VM

## Common mistakes

- **Vendoring the VM source instead of linking the library** — include `elara.h` and link `libelara.a` or `libelara.so`.
- **Holding `elara_to_string` pointers across calls** — the pointer is only valid until the next allocation or collection; copy the bytes.
- **Forgetting to root values held only in C locals** — call `elara_gc_push_root`/`elara_gc_pop_roots`.
- **Expecting a native module to be blocked by `--sandbox`** — host-registered native modules always load; only `.so` filesystem loading is gated by `ELARA_CAP_NATIVE`.
- **Freeing userdata payloads in C** — the state owns them and calls the finalizer.
- **Forgetting `-lm -lpthread -ldl` on Linux** — static Rust libraries need those system libraries.
