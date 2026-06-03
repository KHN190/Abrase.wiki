# 4. Effect System

An extension of the classic type system. Side effects are made explicit in signatures.

A behavior is a **side effect** only if it is observable outside the current computation. The following are **not** side effects: arithmetic, comparisons, struct/array construction and reads, mutation of locally owned data, `let`/`let mut` bindings, closures, pure function calls, and internal memory management (alloc/drop/ref/region). Runtime traps (div-by-zero, out-of-bounds, stale handle) are invariant violations, not effects. Heap allocation is a side effect (it modifies allocator state), but is not tracked in the type system — tracking it would infect every struct and array construction, and OOM is treated as a fatal trap rather than a handleable failure.

Built-in effects:

* `<total>` — pure, default
* `<div>` — diverges
* `<exn<E>>` — throws
* `<IO>` — file, network, graphics, time, heap alloc
* `<nondet>` — random numbers, non-determinism (`Random` in signatures)

`<nondet>` is separate from `<IO>` so a function can declare non-determinism without requesting full IO access.

Users can declare custom effects.

```rust
fn add(x: Int, y: Int) -> Int { x + y }      // <total>
fn divide(x: Int, y: Int) -> <exn<DivErr>> Int { ... }

fn map<T, U, e>(xs: List<T>, f: (T) -> <e> U) -> <e> List<U>  // effect polymorphic
```

Handling built-in `<exn>`:

```rust
// turn a throwing computation into a Result
let result = handle divide(x, 0) {
  return v => Ok(v),
  exn e   => Err(e),
};
```

A fallible (`<exn>`) call's result must be either consumed with `?`, matched, or handled. The one exception is the return position of a fallible function. In a fallible tail, an `if`/`match`'s value branches must be uniform or plain (`if c { f() } else { 7 }` is rejected; `if c { f()? } else { 7 }` is ok).

`<IO>` and `<nondet>` are type-level annotations — they mark which functions touch the outside world, but their implementations are native and cannot be intercepted via `handle`. To mock or control them, wrap them in a user-defined effect:

```rust
effect clock { op now() -> Int }

fn timed_task() -> <clock> Unit {
  let t = clock.now();
  println("started at {t}");
}

// production: forward to built-in
handle timed_task() {
  return _      => (),
  clock.now     => resume(now()),
};

// test: inject fake time
handle timed_task() {
  return _      => (),
  clock.now     => resume(0),
};
```

Custom effect:

```rust
effect logger { op log(msg: String) -> Unit }

handle work() {
  return v          => v,
  logger.log msg    => { println("[log] {msg}"); resume(()) },
}
```

* Effects are sets (order irrelevant).
* `main() {}` must be pure (all effects handled), or annotated `@cart` — which permits the effects the runtime provides as natives (host-discharged; see `Appendix-Myriad-Runtime-Spec.md §8.1`).

## Handler Rules

Effect arms (`effect.op => body`) must **always** call `resume(x)`, `return(x)`, or `throw(e)` on every path. A body that falls through without one of these leaks the captured continuation — the compiler rejects it.

The three differ in where control goes next. `resume(x)` feeds `x` back as the op's result and runs the suspended body; when it finishes, control returns to the arm. `return(x)` also feeds `x` and runs the body, but the body's result becomes the handle value directly — the arm does not regain control. `throw(e)` abandons the body without finishing it and routes `e` to the enclosing `exn` arm.

```rust
handle computation {
  logger.log msg =>
    if msg.length > 10 then resume(())
    else return(0)    // ✓ both branches diverge
    // ✗ no else: one path falls through
}
```

`return` and `exn` arms have no such constraint — they are plain expressions.

## Handler lifetime

A handler cannot outlive the body it wraps — when the body returns the handler is gone. Every cart is one `main()` that runs for the program's lifetime, yielding to the host each frame via a host-native effect and resuming on the next. `main`'s stack persists across all frames, so any `handle` installed in `main`'s body spans frames natively — there is no per-frame fresh-stack limitation.

## `@cart` — persistent-main carts

`@cart` on `main` lets `main` declare the effects the runtime provides as natives — the host discharges them at the frame boundary, so they need no in-cart handler. `frame.present()` yields to the host each frame; all stack state persists across yields.

```rust
@cart
fn main() -> <frame, Graphics, IO> Unit {
  let mut world = World { ... };
  loop { step(&mut world); frame.present() }
}
```

A `@cart main` must declare every effect it hands over to Myriad runtime. Each handed in effect must be a host built-in effect (`Appendix-Myriad-Runtime-Spec.md §8.1`); a non-built-in effect is rejected, since the host has no native to discharge it. A plain (non-`@cart`) `main` must be pure.

## Current Limitations (WIP)

- **Multiple `resume`** — calling `resume` more than once in a single arm invocation is not yet implemented. Each arm invocation must call `resume` exactly once.
