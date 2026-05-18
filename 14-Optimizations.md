# 14. Optimizations

## Call Overhead

We have 4 function paths, evaluated by N of opcode:

**Inline arithmetic** (`Add`, `Sub`, `FAdd`, `FMul`, …) — 1 opcode. Int and Float arithmetic both go through dedicated opcodes; the runtime branches on the value tag inside the helper.

**Bytecode fn** — `N×Move + Call`.

Pushes a frame, interprets the body, pops on `Ret`.

**Native fn** (builtins: `sin`, `cos`, `print`, `now`, type conversions) — `N×Copy + Call`.

The Rust closure is resolved once at module load (parallel `Vec<Option<NativeFn>>` indexed by `fn_id`); per-call cost is a vector index, an `Rc::clone` and a stack-buffer fill (`[Value; 8]`) for args. No frame push, no HashMap probe, no heap allocation.

**Host fn** (CLI-registered FFI) — `~N+6`

Goes through the device-port protocol (`Deo`/`Dei` on device `0xF0`). Each opcode hits the device table. Most expensive path.

**TCO** (tail-recursive self-call) — `N×Move + Jmp`. Reuses the current frame; no push.

## Compiler: Constant Folding

Pure constant expressions are collapsed to a single `PushConst` at compile time. Covered: integer and float arithmetic and comparisons, boolean logic, unary negate and not. Applied recursively. Division by a literal zero is not folded.

## Compiler: LICM

Before codegen, `let` bindings inside loop bodies are hoisted out if the bound name is never mutated in the loop and the right-hand side is pure (no calls, no refs, no assignments, all identifiers from outer scope). Operates on the AST; no new opcodes.

## Compiler: TCO

Self-recursive calls in tail position — the return expression of a block, or the tail of an `if` or `match` arm — are rewritten to move arguments into parameter slots and `Jmp` back to the function entry. Frame depth stays constant regardless of recursion depth.

## Runtime: NaN-boxed Value

`Value` is a single 64-bit word. Floats use standard IEEE 754. All other types — `Int`, `Bool`, `Char`, `Unit`, heap handles, box references, string constants — live in the quiet-NaN payload with a 3-bit tag. Integers within ±2^47 are stored fully inline. Only integers outside that range and heap strings need a separate allocation.

## Runtime: Free-list Allocation

Both the heap and the box pool recycle freed slots: on release, the slot index goes onto a free list; the next allocation pops from it before growing the backing store. Slot reuse on the heap increments a generation counter, so any stale handle to a freed slot is detected immediately.

## Runtime: Deep Forget

When `break`, `return`, or `throw` removes a value from a region early, the runtime walks all heap cells reachable from that value and removes each from the region table before the region pops. A visited set prevents re-entrancy on shared or cyclic structures. Without this, `region_pop` would encounter already-freed cells and fault.
