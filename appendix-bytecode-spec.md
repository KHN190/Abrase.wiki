# Polka / Myriad Spec

Polka is the bytecode. Myriad is the runtime. The compiler emits Polka **cartridges** (`.pk`); any conforming Myriad host can load and execute them.

This file is the single source of truth for both bytecode and runtime behavior.

## VM Spec Sheet

64 regs/frame (mask fits one `u64`) · 65 535 slots/cell · 65 535 constants/fn · 65 535 fns/cart · 2^24 heap slots · 2^24 generations/slot · 4-byte instructions

## 1. Data Model

- **Value**: untagged `u64`. Type is implied by the opcode and by mask bits maintained alongside.
- **Frame**: `{func_id, ip, base_reg, dest_reg, mask:u64}`. 64 registers per frame; `mask` marks which registers hold heap handles.
- **Cell**: heap object holding `N` `u64` slots, each tagged value-or-handle. The per-slot tag is maintained by the VM alongside the cell and is **not** addressable through `ld` / `st` — `alloc` zero-initialises both data and tags; subsequent writes maintain the tag automatically from the writing register's handle bit. Reference-counted, with a generation counter so freed-then-reused slots can be distinguished. Continuation and snapshot cells are normal cells with documented slot layouts.
- **Region stack**: stack of regions; each region records cells allocated under it. Popping a region force-frees them.
- **Handler stack**: independent of the call stack. Each element binds one active `handle` block — its effect id, dispatch table, most-recent continuation cell, and pending return arm (if any).

Sentinels: `HANDLE_NONE` (null handle), `0xFFFF` (dispatch no-match).

## 2. Cartridge Format (`.pk`)

A cart is a packed byte stream of four parts in fixed order. No section offsets — each part is count-prefixed, and the next part begins immediately after.

```h
HEADER (12 bytes)
  magic:4              0xECFF00EC
  version:2            0x0100
  flags:2
  entry_fn_id:4

FUNCTION TABLE
  count:4
  entry                { kind:1, ... per-kind fields, see Wire-Format appendix }

PAYLOADS (per function, in table order)
  Bytecode:  constants, const handle-mask, string pool, code
  Native:    UTF-8 import name
```

All multi-byte integers are little-endian. Exact byte-level encoding of each function entry and each opcode lives in `Appendix-Wire-Format.md`. Debug info lives in a sidecar `.pkd` file. There is no load-time device gate; `DEI`/`DEO` against an absent device traps at execution time.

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

`+off` is relative to the **next** instruction (PC after the branch). `off == 0` falls through.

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

Offsets are in 64-bit slots; offset 0 is the first slot. A handle is an opaque `u64`; `HANDLE_NONE = u64::MAX`. Rc and generation are not addressable through `ld` / `st`.

### 4.7 Heap — `0x1f`–`0x20`

| `0x1f` | `alloc r_a, size` — up to 65 535 slots |
| `0x20` | `drop r_a` — rc_dec; reclaim at zero |

RC increment is implicit on assignment to a handle-bit register; only `drop` is explicit.

### 4.8 Host I/O — `0x21`–`0x22`

| `0x21` | `dei r_a, r_b` — read port `low16(r_b)` → `r_a` |
| `0x22` | `deo r_a, r_b` — write `r_a` to port `low16(r_b)` |

### 4.9 Effect — `0x23`–`0x24`

| `0x23` | `handle r_a, effect_id` — push handler frame; `r_a` holds the dispatch-table handle |
| `0x24` | `resume r_a, r_b` — resume the active handler's pending continuation; deliver `r_b` as the effect op's result; the body's eventual final return value will land in `r_a` of this arm's window |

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

**Native calls** (`call` / `call_reg` against a Native chunk) run synchronously: arg passing is identical to bytecode (a new window after the caller's), the result lands in the caller's `dest_reg`, and control returns to the next instruction with no observable frame transition.

**`ret` from the entry frame** halts the VM cleanly; the returned value is the program result. `System.0x01` is the explicit-halt equivalent.

The VM dispatches opcodes inside the current chunk. On `call`, `ret`, or resume-induced function change, it re-fetches the new chunk and continues. Halt is signalled via `System` port `0x01` (clean exit) or `0x02` (panic).

## 6. Effect Protocol — Dispatch device `0xE0`

A `handle` block installs a handler frame; effect ops compile to a fixed `DEO`/`DEI` sequence against `0xE0`. The cart never touches the handler stack directly.

### 6.1 Handler frame, body, and continuation

`handle r_a, effect_id` pushes a handler frame onto the handler stack. The **body** of the handler is the call frame opened by the next `call` / `call_reg` executed after `handle` — the first such frame, while this handler is on top, is recorded as that handler's body frame.

An effect op is compiled inline into the body: the `DEO 0xE000` does **not** suspend the body frame in the call-stack sense. The body keeps the same frame on the call stack; what it loses is the register state at the DEO site, which the VM saves into a fresh **continuation cell** before the arm is called. The "suspended computation" referred to elsewhere is the body frame, whose place in the call stack is preserved naturally — the arm runs *under* it via `call_reg`, and the call-stack already remembers where to return.

The continuation cell is therefore opaque: it carries only the register snapshot, the resolved `(arm_fn_id, env)` for the next lookup ports, and a *consumed* flag. There is no resume-PC field; the resume point is the natural return-point of the arm's `call_reg` in the body. User code never observes the cell directly.

### 6.2 Ports

| Port | Dir | Semantics |
|---|---|---|
| `0x00` | out | Write `(effect_id<<8) \| op_id`. VM walks handlers top-down for a matching `effect_id`, snapshots the body's register window into a fresh continuation cell (attached to the matching handler frame), resolves `(arm_fn_id, env)` from that handler's dispatch table. **The arm is not invoked here.** |
| `0x00` | in | The resolved arm `fn_id`, or `0xFFFF` (`DISPATCH_NO_MATCH`) if no handler matched. |
| `0x01` | out | Pop the top handler frame; reclaim every continuation cell it owned. Value ignored. |
| `0x02` | in | The resolved arm env (handle or 0). |
| `0x03` | out | Set the active handler's pending return-arm `fn_id`. |
| `0x04` | out | Set the active handler's pending return-arm env. |

Port `0x00 in` and `0x02 in` reflect the most-recent lookup; they are only meaningful inside the codegen sequence in §6.4.

### 6.3 Dispatch table

`handle r_a, effect_id`: `r_a` holds a heap handle to a cell of `2 * n_ops` slots, one `(arm_fn_id, env)` pair per op:

```
slot[2*i    ] = arm_fn_id_i   (u16 in the low bits; 0xFFFF = no entry)
slot[2*i + 1] = env_i         (handle or value)
```

A lookup index past the table, or an `arm_fn_id` outside `0..=0xFFFF`, yields `DISPATCH_NO_MATCH` and the walker continues outward. `HANDLE_NONE` for `r_a` installs a handler whose entries are all empty.

### 6.4 Codegen sequence for an effect-op call

```
pushconst   key_reg, (effect_id<<8) | op_id
pushconst   port_reg, (0xE0<<8) | 0x00
deo         key_reg, port_reg          ; lookup + snapshot + alloc cont cell
dei         fn_reg,  port_reg          ; receive arm fn_id (or 0xFFFF → trap)
pushconst   env_port_reg, (0xE0<<8) | 0x02
dei         env_reg, env_port_reg      ; receive arm env
pushconst   ret_env_reg, 0             ; placeholder; meaningful only on the
                                       ;   return-arm path (§6.6)
<stage args: r0 = env_reg, r1 = ret_env_reg, r2.. = user args>
call_reg    dest_reg, fn_reg
```

The `call_reg`'s `dest_reg` is the register that receives the effect op's result — either the arm's return value (if the arm returns without resuming) or the value delivered by `resume` (if the arm resumes).

### 6.5 Arm calling convention

Arms are ordinary bytecode functions; the window the arm sees:

```
r0 = env             (handler's env for this op)
r1 = k_or_ret_env    (0 for op arms; the return-arm env on the return-arm path)
r2..r(2+nargs-1)     (user args of the effect op, in source order)
```

The arm receives **no explicit continuation handle**: the continuation it can resume is implicit — the most-recent unconsumed cell on the active handler frame, allocated by the `DEO 0xE000` that brought the arm here. (Nested handle blocks under the same arm push a deeper handler frame, so "active handler" remains unambiguous.)

While the arm runs the handler frame is still on the stack. The arm may `resume` the suspended body (§6.6) or return normally — a normal return abandons the continuation, and its value flows through ordinary `ret` to the body's `call_reg` `dest_reg`.

### 6.6 Return arm

When the **body** frame (§6.1) returns normally — either because no effect was raised, or because an arm returned without resuming — the return value is **rerouted** into the handler's pending return arm instead of the caller's `dest_reg`. The same routing applies to any arm-continuation frame rooted in that body (see §6.7). The return arm receives:

```
r0 = pending_return_arm_env
r1 = 0
r2 = body's return value
```

Its own return value flows to the original caller of the handle block. The return arm is responsible for emitting `DEO 0x01` to pop the handler frame before it returns.

### 6.7 `resume` and single-shot

`resume r_a, r_b`: restart the active handler's pending continuation (the cell allocated by the most-recent `DEO 0xE000`). `r_b` is delivered to the body's `call_reg` `dest_reg` as the effect op's result, the body resumes execution from the instruction after that `call_reg`, and the cell is marked consumed. A second `resume` against the same continuation traps.

`r_a` is **not** a continuation handle (the active continuation is implicit). It names the register in the arm's own window where the body's eventual final value will land — when the body later runs to completion (or itself returns into a return arm), the result is delivered into this arm-continuation's `r_a` and the arm resumes after the `resume` instruction.

The current core is single-shot — no port or opcode clones a continuation. A future revision may add multi-shot through a new port without changing existing semantics.

## 7. Region Protocol — Region device `0xE1`

| Port | Dir | Semantics |
|---|---|---|
| `0x00` | out | Push a new region onto the region stack. |
| `0x01` | out | Pop the top region; **force-free** every cell recorded under it (independent of rc). |
| `0x02` | out | Deep-forget: walk handles reachable from the operand and detach each from the region table. |

The region stack is **empty at program start** — there is no implicit root region. Allocations made while the stack is empty are managed by rc alone.

While a region is active, every newly allocated cell — including the continuation cells produced by `DEO 0xE000` — is attached to whichever region was on top at the moment of allocation, and stays attached to it across `call` / `ret` until the region is popped or the cell is explicitly forgotten (`DEO 0xE102`). A cell belongs to at most one region.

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

`__to_str(v: u64) -> handle`: fallback string conversion used at sites where compile-time dispatch can't pin the type (notably effect-op return values). If `v` is a string handle, return it unchanged (rc bumped on the way out). Otherwise format the raw `u64` as a signed `i64` decimal and return a freshly allocated string cell. Typed helpers (`__int_to_s` etc.) are preferred when the type is known.
| system | `halt`, `abort` |

A cart that references a name the host has not registered fails to load with `unresolved import: <name>`.

Additional natives are layered in by extensions — see §11.

## 10. Sandbox Stance

User code may corrupt its own behavior arbitrarily. The VM enforces a single boundary: user code cannot threaten the embedding. Worst outcome is a clean halt with an error. Host function safety is the embedding's responsibility.

Out of memory halts the VM directly; there is no user recovery path.

## 11. Extending Myriad

Anything beyond pure computation is an **extension**: a host may register additional imports and may invoke exports. Imports register through `register_native(name, fn)` + `register_host_fn(decl)`; an unregistered name causes `unresolved import: <name>` at load time.

A portable extension is defined by a separate spec fixing a namespace, each import's signature and semantics, expected exports, and normalization rules so different backends implement it uniformly. Carts that touch no extension run on a bare core host.

Core ships no built-in effects.

## 12. Stability

Immutable: opcode set and encoding, instruction formats, core device port semantics (System / Console / Dispatch / Region), mandatory imports set.

Mutable in 1.0-experimental: cartridge header layout, heap object representation, region table internals, handler frame internals, register allocation strategy. New opcodes may be added in `0x2e`–`0xff`; new mandatory imports may be added; existing semantics do not change. Extension import sets are versioned independently of this spec.
