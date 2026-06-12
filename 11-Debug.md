# CLI

```
abrase run     <file.abe> [flags]   compile and execute main()
abrase check   <file.abe>           type-check only; no execution
abrase disasm  <file.abe> [flags]   compile and dump bytecode
abrase explain <file.abe>           AST → typeck → bytecode chain
abrase export  <file.abe> <out.pk>  compile and write a .pk cartridge
abrase load    <file.pk>  [flags]   load and execute a .pk cartridge
```

Debug flags (run / load):

```
--trace      one line per opcode executed  →  [fn#id:pc] op   (stderr)
--handlers   handler push / resume / pop events               (stderr)
--leak       dump every live heap cell after exit             (stderr)
--debug      alias for --trace --handlers
BREAK_AT=<fn>:<pc> | <file.abe>:<line>   env: dump register window there
TRACE_FN=<fn>[,<fn>]                     env: limit --trace/--debug to these fns
```

Compile flags (run / disasm / export): `--root <dir>` · `--int32` · `--no-builtin`.

## --debug output (stderr)

`abrase run --debug` emits three layers:

**Compile-time:**
- `[lower]` — declaration lowering, effect op counts
- `[COMPILE]` — function index and name as each fn is compiled
- `[CALL]` — call site resolution (Function / EffectOpDispatch / etc.)
- `[emit_handle_install]` — handle block wiring (effect_id, op_count)
- `[FUNC_MAP]` — full name→index table after compilation
- `[BYTECODE]` — raw instruction emission

**Runtime trace:**
- `[<fn_name>#<fn_id>:<pc> @<line>] <op>` — one line per instruction executed; `@<line>` is the source line from debug info

Every trace event also carries the current function's register window and a handle-mask, so a host sink can show variable values at any op. The CLI exposes this as a host-side breakpoint: `BREAK_AT=<fn>:<pc>` or `BREAK_AT=<file.abe>:<line>` dumps the window at that op, each register annotated `(handle)` when it holds a heap handle. The VM only emits events — matching and rendering live in the host. Hosts holding the VM (e.g. between frames) can decode any register via `vm.render_value(raw, is_handle, depth)` — a read-only structural heap dump (`[12, [5, 6]]`); stale handles render as an error string. `TRACE_FN=<fn>[,<fn>]` limits tracing to the named functions (VM-side filter).

**Handler events:**
- `[handle] push ...` — handler frame pushed
- `[resume] -> ...` — continuation resumed

## disasm output

`abrase disasm` prints each compiled function with its register count, constant pool, and instructions. Native built-ins show as `<native, params=N>`. User functions show full instruction listings with register assignments.

## Debug info

Each compiled function carries a per-op source-line table (`BytecodeChunk.lines`, parallel to `code`; empty = stripped). Each function also records its source file (`src_file`, filled host-side from the loader — the compiler stays filesystem-agnostic). Both are written as an optional trailing section of the `.pk` cartridge (deduplicated file pool) — old runtimes ignore it, carts without it still load, and a corrupt section degrades to stripped instead of blocking execution. Carts are therefore self-contained for debugging: `BREAK_AT=<file>:<line>` works on a bare `.pk` with no source tree. Optimization passes that delete instructions keep the table aligned. Consumers: trace output (`@line`), `BREAK_AT=<file>:<line>`, and runtime errors (`[fn#id:pc @line] …`).
