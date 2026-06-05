# 12. Optimizations

Every compiler optimization below is semantics-preserving — it may only remove provably redundant work, never change a program's result, memory behavior, or error; each can be disabled individually for diagnosis.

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

## Compiler: Scalar Drop Elision

A scope-exit `Drop` is emitted only for block-locals that may hold a heap handle. The need is decided per binding from its known type at definition (`!type_is_unboxed`), so a scalar binding (`Int`/`Float`/`Bool`/`Char`/`Unit`) emits no `Drop` — that `Drop` was always a runtime no-op. Default on; cuts ~5–15% of executed opcodes on compute-heavy code with no semantic change.

## Compiler: Leaf-Fn Inlining

An AST→AST pass before codegen replaces a call to a small leaf function with `{ let p_i = arg_i; <body> }`, with parameters renamed to fresh names. A function qualifies when it has no effects, no generics, plain `Bind` parameters, and a body that is non-recursive, binding-free, return-free, and ≤24 AST nodes. Inlining never crosses a module boundary: identifiers resolve relative to their module, so the pass builds one inlinable map per module (tracked via `ModEnter`/`ModExit`). Default on (`ABRASE_NO_INLINE` to disable); removes the whole `Move`/`Call`/`Ret` sequence per call site — call-dense code gains up to 3× throughput (leaf_calls bench −66% time).

## Compiler: Copy Coalescing

A bytecode peephole over per-pc register liveness (backward fixpoint, `dataflow.rs`): when an instruction writes `s` and the next instruction is `Copy(d, s)` with `s` dead afterwards, the producer is retargeted to write `d` directly and the `Copy` is deleted, with all branch offsets remapped. Skipped when the `Copy` is a branch target, the producer's dest is runtime-entangled (`Raise`/`Resume`/`Handle`/`Dei`), or `d` is an arg-staging slot (≥ `reg_count`). Runs to fixpoint. Default on (`ABRASE_NO_COALESCE` to disable); cuts ~2–12% of executed opcodes on top of elision and inlining.

## Compiler: Copy Propagation

A forward pass over the same register liveness: after a scalar `Copy(d, s)`, later pure reads of `d` are rewritten to read `s` directly, and copies whose destination is then dead are deleted (branch offsets remapped). Handle-holding registers are never touched — deleting a handle `Copy` would drop its refcount increment. Mappings are invalidated at branch targets, suspension ops, redefinitions, and destructive reads of the source. Default on (`ABRASE_NO_COPY_PROP` to disable); cuts ~1–6% of executed opcodes on top of the passes above.

## Compiler: Typed-Ld Drop Elaboration

Field, element, and variant loads are pessimistically treated as handle-producing; when the type checker proves the loaded value scalar (`Int` record/tuple fields, `Array<Int>` elements, match tags, scalar variant payloads), the destination is not marked as a handle, so no cleanup `Drop` is emitted for it and copy propagation is free to rewrite through it. Synthetic bindings (closure environments) stay pessimistic. Default on (`ABRASE_NO_TYPED_LD` to disable); cuts ~4–5% of executed opcodes on field-heavy code.

## Compiler + Runtime: Tail-Resumptive Handler Fast Path

An effect arm whose only completion is a tail `resume(expr)` already compiles to a plain `Ret` — the continuation cell and full register snapshot taken at `raise` are never read on that path. The compiler marks such arms in the dispatch table (a flag bit on the arm's fn-id entry), and `raise` then performs a plain call: no cell allocation, no snapshot, identical frame shape and semantics. Mixed handlers specialize per arm; non-tail arms keep the suspension path. Default on (`ABRASE_NO_TAIL_RESUME` to disable); ~3× on effect-dense loops (the dominant shape for `@cart` per-frame effects).

## Runtime: Type-Agnostic Value

`Value` is a single 64-bit word with no tag. Type is known from compiler, which emits typed OpCode, and emits compiler masks (for constants and frame registers). The interpreter sees u64 for everything.

## Runtime: Free-list Allocation & Generation

The heap recycles freed slots: on release, the slot index goes onto a free list; the next allocation pops from it before growing the backing store. Slot reuse increments a generation counter, so any stale handle to a freed slot is detected immediately.

## Runtime: Register Mask Tracking

Each frame maintains a 2×u64 bitmask tracking which of its 128 registers hold heap handles vs. plain values. This enables proper reference-counting on `Drop` and correct snapshot-restore for suspension.

## Runtime: Deep Forget

When `break`, `return`, or `throw` removes a value from a region early, the runtime walks all heap cells reachable from that value and removes each from the region table before the region pops. A visited set prevents re-entrancy on shared or cyclic structures. Without this, `region_pop` would encounter already-freed cells and fault.

## Where This Lands: vs. CPython and V8

End-to-end wall time (hyperfine, Apple Silicon; abrase times include compilation):

| workload | abrase | python3 | node (V8) |
|---|---|---|---|
| ack(3,7) | **31 ms** | 130 ms | 37 ms |
| nqueens(9)¹ | **52 ms** | 112 ms | 36 ms |
| fib(30) | 129 ms | 194 ms | 40 ms |
| fib(32) | **333 ms** | 372 ms | 54 ms |
| nqueens(10)¹ | 247 ms | 220 ms | 42 ms |

¹ the abrase version counts via an effect handler and clones an RC cons-list; the ports count by return value — same algorithm, slightly heavier semantics on the abrase side.

Three takeaways. Abrase sits in CPython's weight class (±30% asymptotically) — for a no-JIT dispatch-loop VM whose safety checks all happen at compile time, matching a 30-year-tuned interpreter is the intended spot. On short tasks abrase wins outright (2–4×): python and node pay 25–35 ms of interpreter startup, while abrase starts cold in ~1 ms including compilation — the cart/CLI use case is exactly this shape. The 5–7× gap to node is JIT-compiled machine code, a different weight class; closing it means native compilation (see 10), not more interpreter passes.
