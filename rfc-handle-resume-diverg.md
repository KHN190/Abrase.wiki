# RFC: Handler Arm Divergence Requirements

## Summary

Handler arms have different control-flow requirements based on type:
- **Effect arms** must diverge (reach `resume`, `return`, or `throw` on all paths)
- **Return and exception arms** may return any value

## Handler Arm Kinds

### 1. Effect Handler (`effect.operation => body`)

Handles an effect operation call. The arm body **must guarantee control diverges** on every code path via one of:
- `resume(x)` — continue with value x
- `return(x)` — exit the enclosing function with x
- `throw(e)` — propagate exception e

**Rationale:** Effect handlers capture the current continuation. If an arm body completes normally, the continuation is leaked (never resumed/returned/thrown). This is a use-error.

```rust
handle computation {
  logger.log msg => 
    // All paths must diverge:
    if msg.length > 10 then
      resume(())
    else
      return(0)   // ✓ both branches diverge
    // ✗ if omit else: path falls through without divergence
}
```

### 2. Return Handler (`return v => body`)

Handles an early return. The arm body may contain any expression.

```rust
handle computation {
  return v => v + 1   // ✓ just an expression, no divergence required
}
```

### 3. Exception Handler (`exn e => body`)

Handles a thrown exception. The arm body may contain any expression.

```rust
handle computation {
  exn e => 0          // ✓ any value
}
```

## Divergence Analysis

An expression **diverges** if control definitely never reaches its exit point:
- **Direct divergence:** `resume(…)`, `return(…)`, `throw(…)`
- **Block:** any statement diverges, or final expression diverges
- **If:** condition diverges, OR (both branches diverge and all branches exist)
- **Match:** all arms present AND all arms diverge
- **Binary ops:** left operand diverges OR right diverges (short-circuit)
- **Other:** field access, index, calls inherit divergence from operands

## Abnormal Exit Sites (6)

Control-flow statements that leave their immediate context:

1. **break** — exit loop
2. **continue** — jump to next loop iteration
3. **return** — exit current function
4. **throw** — propagate exception
5. **?** — question operator (syntactic sugar for exception propagation)
6. **resume** — exit handler arm (only valid inside effect handler body)

## Typechecking Rule

```
For each arm in a handler:
  if arm.kind == Effect(_) and not arm.body.diverges() then
    error: "effect handler arm must call resume/return/throw on all paths"
```

Return and exception arms have no such check.

## Test Cases

- ✓ Effect arm with tail `resume(x)`
- ✓ Effect arm with `return` or `throw`
- ✓ Effect arm with nested if/match where all branches diverge
- ✗ Effect arm with bare value (no divergence)
- ✗ Effect arm with if lacking else branch
- ✓ Return arm with plain expression
- ✓ Exception arm with plain expression
