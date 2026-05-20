# 13. Interpreter Runtime

Myriad executes bytecode through a register-window interpreter with an explicit call stack, a handler stack for effects, and a heap for ref-counted cells.

## Execution Loop

The VM runs a single outer loop. Each iteration selects the current function's bytecode chunk, then dispatches opcodes one by one until the function changes (call, return, or resume). When a function change is detected, the outer loop restarts to re-fetch the new chunk.

## Register Windows and the Call Stack

Each function call allocates a register window at `base_reg`. All register accesses are absolute (`base_reg + r`). The window size is fixed per function and declared in the bytecode chunk as `reg_count`.

`Frame` holds the caller's `{func_id, ip, base_reg, dest_reg}`. On `Call`, the current state is pushed as a new frame and `base_reg` advances past the caller's window. On `Ret`, the frame is popped and the caller's state is restored; the return value is written to `dest_reg`.

## Effect Dispatch and Suspension

When an effect operation is called (`scale.apply(x)`), the compiler emits `DEO dispatch.lookup`. The VM then:

1. Allocates a **continuation cell** on the heap, region-tracked so it is reclaimed when the handler's region exits.
2. Records the suspended function's pc, register base, and function id in the cell.
3. **Snapshots** the suspended function's register window into a child heap cell attached to the cont cell.
4. Looks up the matching arm and its environment and stores them in the cont cell.
5. Calls the arm function.

## Resume

`resume(x)` unwinds back to the suspended function. The arm's current register window is snapshotted off-region so it survives any `region_pop` inside the re-entered function. The suspended function's register window is restored from the cont cell snapshot, and `x` is delivered as the effect operation's return value. When the suspended function eventually returns, the arm's snapshot is restored and execution continues in the arm.

## Return Arm Routing

When a `handle` block includes a `return v =>` arm, its fn_id is registered on the handler frame before the body is called.

When the body or an arm-continuation returns, the return value is routed through the return arm before being delivered to the caller. The return arm is invoked at most once per handler invocation.

## Handler Frame and Cleanup

The handler stack (`self.handlers`) is separate from the call stack (`self.frames`). Each `HandlerFrame` tracks the effect, dispatch table, all cont cells allocated under it, and the pending return arm. When the handler pops, each cont cell allocated under it is removed from the region table and `rc_dec`'d so the cell and its captured snapshot are reclaimed. The region-table removal prevents double-free at `region_pop`; the `rc_dec` ensures the cell and what it captured are actually freed.

## Special Cases

**Resume after consumed continuation**: calling `resume` a second time on the same continuation is a runtime error.

**No handler match**: if no installed handler covers the dispatched effect, no arm is entered. The generated code handles the no-match path directly.
