# 9. Concurrency Model

Abrase has no threads or async/await. Concurrency is expressed through the effect system: a suspended function is a first-class continuation; the handler decides when and how to resume it.

## Coroutines via Effects

Any function whose effect set is fully handled becomes a coroutine. The handler drives execution.

```rust
effect gen { op yield(v: Int) -> Unit }

fn produce() -> <gen> Unit {
  gen.yield(10);
  gen.yield(20)
}

fn sum_yields() -> Int {
  handle produce() {
    return _      => 0,
    gen.yield v   => v + resume(())   // resume re-enters produce; multi-shot
  }
}
// sum_yields() == 30
```

## Multiple Effects

A function can carry multiple effects. Handlers nest — each layer strips one effect.

```rust
effect counter { op bump(by: Int) -> Int }
effect logger  { op note(n: Int) -> Unit }

fn worker(start: Int) -> <counter, logger> Int {
  let a = counter.bump(start);
  logger.note(a);
  let b = counter.bump(1);
  a + b
}

fn main() -> Int {
  handle                          // outer: handles counter
    handle worker(10) {           // inner: handles logger
      return v        => v,
      logger.note _   => resume(())
    }
  {
    return v          => v,
    counter.bump by   => resume(by + by)
  }
}
```

## Branching via Resume

`resume` is multi-shot. A handler can call it more than once to explore multiple execution paths.

```rust
effect choose { op pick() -> Bool }

fn search() -> <choose> Int {
  let a = if choose.pick() { 1 } else { 2 };
  let b = if choose.pick() { 10 } else { 20 };
  a + b
}

fn count_match() -> Int {
  handle search() {
    return v      => if v == 11 { 1 } else { 0 },
    choose.pick   => resume(true) + resume(false)   // explore both branches
  }
}
```
