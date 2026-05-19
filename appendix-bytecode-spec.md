# Appendix A: Bytecode Specification

**Polka** is the bytecode. **Myriad** is the host runtime that executes it. The compiler emits Polka; any conforming Myriad host can load and run a Polka module.

Myriad is entirely unaware of complex types or data structures. And the extended system capabilities shall be provided by the host.

## 1. Module Format (`.pk`)

```
[HEADER, 40 bytes]
  magic:4              = 0xECFF00EC
  version:2            = 0x0100  (1.0)
  flags:2              reserved
  device_mask:32       bitmap of required device IDs (256 bits)
  const_offset:4       byte offset to constants section
  fn_table_offset:4    byte offset to function table
  code_offset:4        byte offset to code section
  debug_offset:4       byte offset to debug section (0 if absent)

[CONSTANTS SECTION]
  count:4
  constant_0..N:8      one 64-bit word per entry

[FUNCTION TABLE]
  count:4
  entry: fn_id:2  reg_count:1  param_count:1  code_offset:4  code_size:4

[CODE SECTION]
  fn_0_bytecode  (4 bytes per instruction)
  ...

[DEBUG SECTION]  (optional)
  source_lines:    pc → (file_id, line, col)
  symbol_names:    function and parameter names
```

`device_mask`: if bit `i` is set and the host does not provide device `i`, the module refuses to load.

## 2. Instruction Layout

Every instruction is exactly 4 bytes:

```
3-register:    [op:8] [r_a:8] [r_b:8] [r_c:8]
reg + imm16:   [op:8] [r_a:8] [imm:16]
imm16 only:    [op:8] [pad:8] [imm:16]
reg+reg+imm8:  [op:8] [r_a:8] [r_b:8] [imm:8]
```

Values exceeding 16 bits live in the constant pool and are loaded via `pushconst`.

## 3. Register Model

64 registers per frame (r0–r63), 64 bits each. Registers are reused at statement and block boundaries. Every call opens a new register window; the VM tracks base and return address internally.

Each frame maintains a mask (one u64) to track which registers hold heap handles vs. plain values.

## 4. Instruction Set

### 4.1 Integer Arithmetic — `0x00`–`0x05`

| Op | Mnemonic | Semantics |
|---|---|---|
| `0x00` | `add r_a, r_b, r_c` | `r_a := r_b + r_c` (i64, wraps) |
| `0x01` | `sub r_a, r_b, r_c` | `r_a := r_b − r_c` (i64, wraps) |
| `0x02` | `mul r_a, r_b, r_c` | `r_a := r_b × r_c` (i64, wraps) |
| `0x03` | `div r_a, r_b, r_c` | `r_a := r_b / r_c`; trap on `r_c == 0` |
| `0x04` | `mod r_a, r_b, r_c` | `r_a := r_b % r_c`; trap on `r_c == 0` |
| `0x05` | `neg r_a, r_b` | `r_a := −r_b` |

### 4.1b Float Arithmetic — Float-tagged

| Mnemonic | Semantics |
|---|---|
| `fadd r_a, r_b, r_c` | `r_a := r_b + r_c` (f64) |
| `fsub r_a, r_b, r_c` | `r_a := r_b − r_c` (f64) |
| `fmul r_a, r_b, r_c` | `r_a := r_b × r_c` (f64) |
| `fdiv r_a, r_b, r_c` | `r_a := r_b ÷ r_c` (f64; IEEE) |
| `fneg r_a, r_b` | `r_a := −r_b` (f64) |
| `flt r_a, r_b, r_c` | `r_a := r_b < r_c` (false if either is NaN) |
| `feq r_a, r_b, r_c` | `r_a := r_b == r_c` (false if either is NaN) |

Float `>` lowers to `flt` with swapped operands. `>=` / `<=` / `!=` are unimplemented as dedicated opcodes; emit-time error or fall through to the integer comparison opcode (which compares NaN-box bit patterns, not float values — caller's responsibility to avoid).

### 4.2 Integer Comparison — `0x06`–`0x0b`

| Op | Mnemonic | Semantics |
|---|---|---|
| `0x06` | `eq r_a, r_b, r_c` | `r_a := r_b == r_c` |
| `0x07` | `neq r_a, r_b, r_c` | `r_a := r_b ≠ r_c` |
| `0x08` | `lt r_a, r_b, r_c` | signed i64 `<` |
| `0x09` | `gt r_a, r_b, r_c` | signed i64 `>` |
| `0x0a` | `lte r_a, r_b, r_c` | signed i64 `<=` |
| `0x0b` | `gte r_a, r_b, r_c` | signed i64 `>=` |

Result is 0 or 1. Floats use `flt` / `feq` (see 4.1b).

### 4.3 Bitwise — `0x0c`–`0x10`

| Op | Mnemonic | Semantics |
|---|---|---|
| `0x0c` | `and r_a, r_b, r_c` | bitwise AND |
| `0x0d` | `or r_a, r_b, r_c` | bitwise OR |
| `0x0e` | `xor r_a, r_b, r_c` | bitwise XOR |
| `0x0f` | `shl r_a, r_b, r_c` | left shift (count mod 64) |
| `0x10` | `shr r_a, r_b, r_c` | arithmetic right shift (count mod 64) |

### 4.4 Control Flow — `0x11`–`0x16`

| Op | Mnemonic | Semantics |
|---|---|---|
| `0x11` | `jmp +off` | `pc += sext(off)` |
| `0x12` | `jz r_a, +off` | if `r_a == 0`, `pc += sext(off)` |
| `0x13` | `jnz r_a, +off` | if `r_a ≠ 0`, `pc += sext(off)` |
| `0x14` | `call r_a, fn_id` | open frame for `fn_id`; result → `r_a` |
| `0x15` | `ret r_a` | return `r_a` to caller |
| `0x16` | `call_reg r_a, r_b` | as `call`, but fn_id read from `r_b` at runtime |

### 4.5 Data Movement — `0x17`–`0x19`

| Op | Mnemonic | Semantics |
|---|---|---|
| `0x17` | `pushconst r_a, idx` | `r_a := constants[idx]` |
| `0x18` | `copy r_a, r_b` | `r_a := r_b`; both live |
| `0x19` | `move r_a, r_b` | `r_a := r_b`; `r_b` emptied |

### 4.6 Memory — `0x1a`–`0x1e`

| Op | Mnemonic | Semantics |
|---|---|---|
| `0x1a` | `ld r_a, r_b, off` | `r_a := heap[r_b + off]` |
| `0x1b` | `st r_a, r_b, off` | `heap[r_b + off] := r_a` |
| `0x1c` | `ldidx r_a, r_b, r_c` | `r_a := heap[r_b + r_c]` |
| `0x1d` | `stidx r_a, r_b, r_c` | `heap[r_b + r_c] := r_a` |
| `0x1e` | `ref r_a, r_b` | allocate 1-slot heap object; store `r_b`; pointer → `r_a` |

Offsets are in 64-bit slot units.

### 4.7 Heap — `0x1f`–`0x20`

| Op | Mnemonic | Semantics |
|---|---|---|
| `0x1f` | `alloc r_a, size` | allocate `size` slots; pointer → `r_a` |
| `0x20` | `drop r_a` | rc_dec; reclaim at zero |

Max single allocation: 65 535 slots (≈ 512 KB). RC is synthesized by the compiler via `drop`; no explicit increment opcode.

### 4.8 Host I/O — `0x21`–`0x22`

| Op | Mnemonic | Semantics |
|---|---|---|
| `0x21` | `dei r_a, r_b` | `r_a := device_read(port = low16(r_b))` |
| `0x22` | `deo r_a, r_b` | `device_write(port = low16(r_b), value = r_a)` |

| Device ID | Device |
|---|---|
| `0x00` | System (exit, halt, panic) |
| `0x10` | Console |
| `0x20` | Screen |
| `0x30` | Audio |
| `0x40` | FileSystem |
| `0x50` | Network |
| `0x60` | Clock |
| `0x70` | RandomSource |
| `0xE0` | Dispatch — VM-internal, always available |
| `0xE1` | Region — VM-internal, always available |

VM-internal devices (`0xE0`–`0xEF`) are handled inline by `deo` and must not appear in the module's device-mask.

### 4.9 Effect Handlers — `0x23`–`0x24`

| Op | Mnemonic | Semantics |
|---|---|---|
| `0x23` | `handle r_a, effect_id` | push handler frame; dispatch table pointer in `r_a` |
| `0x24` | `resume r_a` | resume continuation cell with value in `r_a` |

### 4.10 Immediate Arithmetic — `0x25`–`0x26`

| Op | Mnemonic | Semantics |
|---|---|---|
| `0x25` | `addimm r_a, r_b, imm8` | `r_a := r_b + sext(imm8)` |
| `0x26` | `subimm r_a, r_b, imm8` | `r_a := r_b − sext(imm8)` |

Emitted by codegen when a literal fits in `i8`; semantically equivalent to `pushconst + add/sub`.

### 4.11 Opcode Summary

**39 opcodes**, `0x00`–`0x26`. Slots `0x27`–`0xFF` reserved.

## 5. Calling Convention

1. Look up `fn_id` → `(reg_count, param_count, code_offset)`.
2. Open new register window at `base += previous_reg_count`.
3. Caller places arguments in `r0–r(param_count-1)` of the new window.
4. `ret r_x` writes `r_x` to the caller's target register and pops the frame.

## 6. Stability

**Immutable:** opcode encodings and semantics, instruction formats, constant pool format, module header layout, device catalog.

**Mutable:** heap object layouts, region table management, handler frame internals, register allocation strategy.

## 7. Versioning

Version **1.0-experimental**. New opcodes may be added in `0x27`–`0xFF`; new devices may be added. No existing semantics change.

## 8. Example

```rust
fn add(x: Int, y: Int) -> Int { x + y }
fn main() -> Int { add(2, 3) }
```

```c
.constants
  pool[0] = 2
  pool[1] = 3

.functions
  fn_add (id=0, regs=2, params=2):
    add r0, r0, r1
    ret r0

  fn_main (id=1, regs=3, params=0):
    pushconst r0, 0
    pushconst r1, 1
    call r2, 0
    ret r2

.header
  device_mask: 0x00…   ; no devices required
```
