# Polka / Myriad Spec

Polka is the bytecode. Myriad is the runtime. The compiler emits Polka **cartridges** (`.pk`); any conforming Myriad host can load and execute them.

This file is the single source of truth for both bytecode and runtime behavior.

## VM Spec Sheet

64 regs/frame (mask fits one `u64`) · 65 535 slots/cell · 65 535 constants/fn · 65 535 fns/cart · 2^24 heap slots · 2^24 generations/slot · 4-byte instructions

## 1. Data Model

- **Value**: untagged `u64`. Type is implied by the opcode and by mask bits maintained alongside.
- **Frame**: `{func_id, ip, base_reg, dest_reg, mask:u64}`. 64 registers per frame; `mask` marks which registers hold heap handles.
- **Cell**: heap object `{rc, mask:[u64], slots:[u64]}`. Continuation and snapshot cells are normal cells with documented slot layouts; not separate types.
- **Region stack**: stack of regions; each region records cells allocated under it. Popping a region force-frees them.
- **Handler stack**: independent of the call stack. Each element: `{effect_id, dispatch_table_ptr, region_id, cell_slot, pending_return_arm?}`.

Sentinels: `HANDLE_NONE` (null handle), `0xFFFF` (dispatch no-match).

## 2. Cartridge Format (`.pk`)

A cart is a packed byte stream of four parts in fixed order. No section offsets — each part is count-prefixed, and the next part begins immediately after.

```
HEADER (8 bytes)
  magic:4              0xECFF00EC
  version:2            0x0100
  flags:2

FUNCTION TABLE
  count:4
  entry                { fn_id:2, reg_count:1, param_count:1, code_offset:4 }

DATA POOL
  count:4
  values:8 x count     scalar literals and string-pool handles; handle-typed
                       entries are resolved into heap allocations by the loader

CODE
  4 bytes per instruction; each function's slice is determined from its
  code_offset and the next entry's code_offset (or end-of-cart)
```

Debug info lives in a sidecar `.pkd` file, not in the cart. There is no load-time device gate; `DEI`/`DEO` against an absent device traps at execution time.

## 3. Instruction Layout

Each instruction is 4 bytes. Operands are register ids (8-bit) or immediates (8/16-bit):

```
[op|r_a|r_b|r_c]
[op|r_a|imm16]
[op|     imm16]
[op|r_a|r_b|imm8]
```

Constants exceeding 16 bits live in the DATA POOL and are loaded with `pushconst`.

## 4. Opcodes

46 opcodes, `0x00`–`0x2d`. Slots `0x2e`–`0xff` reserved.

### 4.1 Integer arithmetic — `0x00`–`0x05`

| Op | Form | Semantics |
|---|---|---|
| `0x00` | `add r_a, r_b, r_c` | i64, wraps |
| `0x01` | `sub r_a, r_b, r_c` | i64, wraps |
| `0x02` | `mul r_a, r_b, r_c` | i64, wraps |
| `0x03` | `div r_a, r_b, r_c` | trap on `r_c == 0` |
| `0x04` | `mod r_a, r_b, r_c` | trap on `r_c == 0` |
| `0x05` | `neg r_a, r_b` | i64 negate |

### 4.2 Integer comparison — `0x06`–`0x0b`

`eq neq lt gt lte gte` — `r_a := r_b cmp r_c`, result 0 or 1, signed i64.

### 4.3 Bitwise — `0x0c`–`0x10`

`and or xor shl shr` — `shr` is arithmetic; shift count taken mod 64.

### 4.4 Control flow — `0x11`–`0x16`

| Op | Form |
|---|---|
| `0x11` | `jmp +off` |
| `0x12` | `jz r_a, +off` |
| `0x13` | `jnz r_a, +off` |
| `0x14` | `call r_a, fn_id` — open new frame, result → `r_a`. If `fn_id` points at a native chunk (an import), the host function runs in place with args read from the new window and result written to `r_a`. |
| `0x15` | `ret r_a` — write to caller's `dest_reg`, pop frame |
| `0x16` | `call_reg r_a, r_b` — `fn_id` read from `r_b` at runtime |

### 4.5 Data movement — `0x17`–`0x19`

| `0x17` | `pushconst r_a, idx` — `r_a := DATA_POOL[idx]` |
| `0x18` | `copy r_a, r_b` — both live afterwards |
| `0x19` | `move r_a, r_b` — `r_b` cleared (mask bit cleared too) |

### 4.6 Memory — `0x1a`–`0x1e`

| `0x1a` | `ld r_a, r_b, off` — `r_a := heap[r_b + off]` |
| `0x1b` | `st r_a, r_b, off` — `heap[r_b + off] := r_a` |
| `0x1c` | `ldidx r_a, r_b, r_c` |
| `0x1d` | `stidx r_a, r_b, r_c` |
| `0x1e` | `ref r_a, r_b` — alloc 1-slot cell holding `r_b`; pointer → `r_a` |

Offsets are in 64-bit slots.

### 4.7 Heap — `0x1f`–`0x20`

| `0x1f` | `alloc r_a, size` — up to 65 535 slots |
| `0x20` | `drop r_a` — rc_dec; reclaim at zero |

RC increment is implicit on assignment to a handle-bit register; only `drop` is explicit.

### 4.8 Host I/O — `0x21`–`0x22`

| `0x21` | `dei r_a, r_b` — read port `low16(r_b)` → `r_a` |
| `0x22` | `deo r_a, r_b` — write `r_a` to port `low16(r_b)` |

### 4.9 Effect — `0x23`–`0x24`

| `0x23` | `handle r_b, effect_id` — push handler frame; `r_b` is the dispatch-table handle |
| `0x24` | `resume r_a, r_b` — resume the continuation in `r_a`, deliver `r_b` as the effect op's return value |

See §6 for the full protocol.

### 4.10 Immediate arithmetic — `0x25`–`0x26`

| `0x25` | `addimm r_a, r_b, imm8` — sign-extended |
| `0x26` | `subimm r_a, r_b, imm8` — sign-extended |

Codegen uses these when a literal fits in `i8`.

### 4.11 Float — `0x27`–`0x2d`

IEEE 754 f64.

| `0x27` | `fadd` | `0x2a` | `fdiv` |
| `0x28` | `fsub` | `0x2b` | `fneg r_a, r_b` |
| `0x29` | `fmul` | `0x2c` | `flt` |
|        |        | `0x2d` | `feq` |

`flt` and `feq` return 0 / 1; both false if either operand is NaN. `>` lowers to `flt` with operands swapped. `>= <= !=` have no dedicated opcode; emit-time error.

## 5. Calling Convention and Execution Loop

1. Look up `fn_id` → `(reg_count, param_count, code_offset)`.
2. `base_reg += previous reg_count`.
3. Caller places args in `r0..r(param_count-1)` of the new window.
4. `ret r_x` writes `r_x` to caller's `dest_reg`, pops the frame.

The VM dispatches opcodes inside the current chunk. On `call`, `ret`, or resume-induced function change, it re-fetches the new chunk and continues. Halt is signalled via `System` port `0x01` (clean exit) or `0x02` (panic).

## 6. Effect Protocol — Dispatch device `0xE0`

A `handle` block installs a handler frame; effect ops compile to `DEO` / `DEI` against `0xE0`.

| Port | Dir | Semantics |
|---|---|---|
| `0x00` | out | Write `(effect_id << 8) \| op_id`. VM walks the handler stack top-down, finds the matching handler, allocates a continuation cell, snapshots the suspended frame into it, then calls the arm. |
| `0x00` | in | After lookup: arm `fn_id`, or `0xFFFF` if no handler matched. |
| `0x01` | out | Pop the top handler frame; rc-decrement all cells it allocated. |
| `0x02` | in | Read the handler environment from the active cell. |
| `0x03` | out | Set the pending return-arm `fn_id` for the active handler. |
| `0x04` | out | Set the pending return-arm environment. |

Continuation cell slot layout:

```
[0] suspend_pc        [5] dispatch_fn_id
[1] suspend_base      [6] dispatch_env
[2] dest_reg          [7] regs_snapshot_slot
[3] alive             [8] regs_count
[4] suspend_func
```

`resume` restores the register snapshot, delivers its value as the effect op's result, and clears `alive`. A second `resume` against a consumed cell traps. Multi-shot resume is supported by cloning the snapshot before delivery.

## 7. Region Protocol — Region device `0xE1`

| Port | Dir | Semantics |
|---|---|---|
| `0x00` | out | Push a new region onto the region table. |
| `0x01` | out | Pop the top region; force-free all cells recorded under it. |
| `0x02` | out | Forget a handle: detach it from the region table (deep). |

## 8. Devices

Myriad is a language runtime: host capabilities reach the cart through **imports** and **exports** (§9, §11), not device ports. The cart never names a host resource directly.

Four reserved device IDs remain. `0xE0` Dispatch (§6) and `0xE1` Region (§7) are VM operations through port encoding — mechanism, not user-facing; the cart never writes them from source (the compiler emits them while lowering `handle` / `resume` / `region`). `0x00` System and `0x10` Console are conventional in-process channels (halt/panic, stdin/stdout/stderr), kept as devices because that is all they are.

### 8.1 System (`0x00`)

| Port | Dir | Semantics |
|---|---|---|
| `0x00` | in | Spec version: `[major:16][minor:16][patch:32]`. |
| `0x01` | out | Halt. Low 32 bits = exit code. |
| `0x02` | out | Panic. Value is a string handle; host prints to stderr, halts with code 1. |
| `0x03` | in | Module load flags. |

### 8.2 Console (`0x10`)

| `0x00` | in | One byte from stdin. `-1` on EOF. |
| `0x01` | out | Low byte to stdout. |
| `0x02` | out | Low byte to stderr. |
| `0x03` | out | Flush stdout and stderr. |

Port encoding: `(device_id << 8) | port_id`. `DEI` / `DEO` against an absent device traps. IDs `0x20`–`0xDF` are unassigned; portable extensions go through imports/exports (§11), not new device IDs.

## 9. Mandatory Imports

Native functions live in the same function table as user bytecode functions, occupying the leading slots. They are invoked via the normal `call` opcode; the interpreter routes by chunk kind. A conforming core host must provide every name below.

| Group | Names |
|---|---|
| console | `print`, `println` |
| float math | `ceil`, `flr`, `cos`, `sin`, `sqrt` |
| int math | `max`, `min`, `abs` |
| float-typed math | `__float_max`, `__float_min`, `__float_abs` |
| conversions | `__int_to_f`, `__char_to_f`, `__bool_to_f`, `__float_to_i`, `__char_to_i`, `__bool_to_i`, `__int_to_c`, `__int_to_s`, `__float_to_s`, `__bool_to_s`, `__char_to_s`, `__string_to_s`, `__unit_to_s` |
| string ops | `__concat`, `__to_str` |
| system | `halt`, `abort` |

A cart that references a name the host has not registered fails to load with `unresolved import: <name>`.

Additional natives are layered in by extensions — see §11.

## 10. Sandbox Stance

User code may corrupt its own behavior arbitrarily. The VM enforces a single boundary: user code cannot threaten the embedding. Worst outcome is a clean halt with an error. Host function safety is the embedding's responsibility.

Out of memory halts the VM directly; there is no user recovery path.

## 11. Extending Myriad

Anything beyond pure computation is layered in by an **extension**: a host may register additional imports and may invoke exports. Imports register through `register_native(name, fn)` + `register_host_fn(decl)`; an unregistered name causes `unresolved import: <name>` at load time.

A portable extension is defined by a separate spec fixing a namespace, each import's signature and semantics, expected exports, and normalization rules so different backends implement it uniformly. Carts that touch no extension run on a bare core host.

Core ships no built-in effects.

## 12. Stability

Immutable: opcode set and encoding, instruction formats, core device port semantics (System / Console / Dispatch / Region), mandatory imports set.

Mutable in 1.0-experimental: cartridge header layout, heap object representation, region table internals, handler frame internals, register allocation strategy. New opcodes may be added in `0x2e`–`0xff`; new mandatory imports may be added; existing semantics do not change. Extension import sets are versioned independently of this spec.
