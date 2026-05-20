# CLI

```
abrase run    [--debug] <file.abe>    compile and execute main()
abrase check  <file.abe>              type-check only; no execution
abrase parse  <file.abe>              dump AST and parser errors
abrase disasm <file.abe>              dump compiled bytecode
```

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
- `[<fn_name>#<fn_id>:<pc>] <op>` — one line per instruction executed

**Handler events:**
- `[handle] push ...` — handler frame pushed
- `[resume] -> ...` — continuation resumed

## disasm output

`abrase disasm` prints each compiled function with its register count, constant pool, and instructions. Native built-ins show as `<native, params=N>`. User functions show full instruction listings with register assignments.
