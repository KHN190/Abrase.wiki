# 10. Error Handling

Recoverable errors use `<exn<E>>`. Unrecoverable faults use `abort`. Effects make error flow explicit in signatures.

## throw and ?

`throw e` raises an exception of type `E`. `?` inside an `<exn<E>>` function propagates the error up — if the call threw, the enclosing function throws too; otherwise it unwraps the value.

```rust
fn div(a: Int, b: Int) -> <exn<Int>> Int {
  if b == 0 { throw 99 } else { a / b }
}

fn pipeline(a: Int, b: Int) -> <exn<Int>> Int {
  let v = div(a, b)?;   // propagates if div throws
  v + 1
}
```

## Catching

Two equivalent ways to catch an exception:

**`match` with `Ok`/`Err` patterns** — concise inline catch:

```rust
fn main() -> Int {
  let ok  = match pipeline(20, 4) { Ok(v) => v,  Err(_) => -1, _ => 0 };
  let err = match pipeline(10, 0) { Ok(_) => 0,  Err(_) => 1,  _ => -1 };
  ok + err
}
```

**`handle` with `exn` arm** — explicit, composable with other effects:

```rust
fn safe_div(a: Int, b: Int) -> Int {
  handle div(a, b) {
    return v => v,
    exn _   => 0,
  }
}
```

## Unrecoverable

`abort(msg: String)` writes to stderr and exits immediately. Drops do not run. Use for invariant violations that should never occur in correct code.

```rust
abort("unreachable: list must be non-empty")
```
