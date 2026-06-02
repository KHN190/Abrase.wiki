# 6. Concurrency Model

Concurrency is expressed through the effect system. Currently this supports single-computation coroutine patterns.

> Multi-shot branching and true multi-task scheduling (multiple independent computations interleaved by a scheduler) requires first-class continuations — `resume` storable as a value — which is not yet implemented.

A *single-shot* but host-rooted continuation enables cooperative multi-task scheduling — hold several conts, resume each in turn. 

## Generator

A function suspends with `yield`; the handler receives each value and drives it forward with `resume`.

```rust
effect gen { op yield(v: Int) -> Unit }

fn range(n: Int) -> <gen> Unit {
  let i = 0;
  while i < n { gen.yield(i); i = i + 1; }
}

fn sum_range(n: Int) -> Int {
  handle range(n) {
    return _     => 0,
    gen.yield v  => v + resume(())
  }
}

fn main() -> Int {
  handle range(5) {
    return _     => (),
    gen.yield v  => { println("{v}"); resume(()) }
  };
  sum_range(5)
}
// prints 0 1 2 3 4
```

## Stateful Handler

Deep handlers fold the value of each `resume(())` into the arm body, so a
running accumulator falls out of the structure without mutation. `let mut`
cannot be captured into a closure or handler arm body (see §5), so this
fold style is the idiomatic way to express state through handlers.

```rust
effect acc { op add(n: Int) -> Unit }

fn compute() -> <acc> Unit {
  acc.add(10);
  acc.add(5);
  acc.add(3);
}

fn run() -> Int {
  handle compute() {
    return _   => 0,
    acc.add n  => n + resume(())
  }
}
// run() == 18
```

## Dependency Injection

The caller defines the behavior; the computation just calls the effect op. Useful for testing.

```rust
effect clock { op now() -> Int }

fn measure() -> <clock> Int {
  let t0 = clock.now();
  work();
  clock.now() - t0
}

// production
handle measure() {
  return v   => v,
  clock.now  => resume(now()),
}

// test: inject fixed time
let tick = 0;
handle measure() {
  return v   => v,
  clock.now  => { tick = tick + 100; resume(tick) }
}
```

## Multiple Effects (WIP)

A function can carry multiple effects. Handlers nest — each layer strips one effect. 

> For WIP: it currently returns a syntax error.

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
  handle
    handle worker(10) {
      return v      => v,
      logger.note _ => resume(())     // discard log
    }
  {
    return v          => v,
    counter.bump by   => resume(by + by)
  }
}
```

## Branching / Search (WIP)

A function can carry multiple effects. Handlers nest — each layer strips one effect. 

> For WIP: it currently returns a syntax error.

```rust
effect choose { op pick() -> Bool }

fn search() -> <choose> Int {
  let a = if choose.pick() { 1 } else { 2 };
  let b = if choose.pick() { 10 } else { 20 };
  a + b
}

fn count_match() -> Int {
  handle search() {
    return v    => if v == 11 { 1 } else { 0 },
    choose.pick => resume(true) + resume(false)
  }
}
// explores all 4 combinations; counts how many sum to 11
```
