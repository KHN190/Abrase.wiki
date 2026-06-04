# 5. Memory Safety

Abrase ensures memory safety at language level. It ensures no undefined behavior and is leak-free.

## Ownership Modes

Every value's mode is inferred from its type.

* **copy** — primitives (`Int`, `Float`, `Bool`, `Char`, `Unit`). Bitwise duplicated at every use; source stays live.
* **move** — strings, arrays, records, variants, closures. Ownership transfers at assignment or call; source is invalidated.
* **share** — `Shared<T>`. Ref-counted; free when ref counts to zero.

```rust
let n = 42;
let m = n;          // copy; n still live

let s = "hello";
consume(s);         // move; s unusable after this line

region {
  let a = Shared(1);
  let b = a.clone();  // rc = 2
}                     // both freed at region exit
```

Drop happens at **last use**, not scope end. The compiler tracks this and emits `Drop` at the right point.

`.clone()` rc-incs a handle (and bit-copies a scalar); the original and the clone are independent bindings, each cleaned up at its own last use.

## Borrows

`&T` is a raw pointer scoped to a `region` block. It does not affect refcount — validity is enforced entirely at compile time. Handler arm bodies are implicit regions.

Reference rules inside a region: many `&T` XOR one `&mut T` XOR move.

A borrow target is a *place*: a binding, or any field/index projection of one (`&mut w.s`, `&mut a[i]`). `&mut` of a projection requires its root to be a `mut` binding or a `&mut` parameter. A `&mut` of a scalar place (`Int`/`Float`/`Bool`/`Char`/`Unit`) is rejected — a scalar has no stable address.

A borrow ends at its last use. A temporary borrow ends when the call it feeds returns, thus sequential `f(&mut w); f(&mut w);` is fine. A named borrow (`let r = &mut w`) is held until its binding leaves scope.

```rust
fn summarize(xs: &Array<Int>) -> Int { ... }

let arr = [1, 2, 3];
region {
  let total = summarize(&arr);  // borrow; no refcount change
}
// arr still owned here
```

Statement-position blocks and loop bodies are implicit regions: no reference may leave them. See below.

### Borrows across effect operations

A borrow may be held live across an effect op (and across loop iterations). `raise` keeps the body's regions in progress (§4.1 runtime spec), so the referent survives the suspension — like `&mut` across Rust's `.await`. Liveness across an op is not a violation; only two things are: a `&T`/`&mut T` passed to the handler (effect-op arg or arm-returned closure) escapes and is rejected; and, once multi-shot resume exists, a `&mut` live across a multi-shot-resumed op aliases on re-entry and must be rejected.

## Regions

A region is a lexical lifetime scope. On entry the VM calls `region_push`, opening a new allocation scope — every subsequent `Alloc` is recorded in the region's slot list (native function is exception). On exit `region_pop` iterates that list and calls `force_free` on every slot.

**Force-free** bypasses refcount entirely. This is sound because the typechecker has already proven no live reference to any slot in the region escapes the region boundary. As a side effect, **rc cycles cannot leak** — the region pop reclaims them regardless of rc.

Implicit regions (no user syntax):

* handler arm body — push on arm entry, pop after `resume` or arm exit
* statement-position block, loop body

Regions inner pops before outer. `fn` bodies are not regions; outside an explicit `region` block, cleanup is by per-block `Drop` emission and refcount alone. This is sound because `Shared<T>` can only be constructed inside an explicit region, so no rc cycle can form outside one.

An **escape-barrier** is set on each region; compiler rejects any reference that would outlive the block.

```rust
region outer {
  let x = Shared(1);
  region inner {
    let y = Shared(2);
  }              // region_pop inner: force_free y
}                // region_pop outer: force_free x
```

## Statics

A `static` is one **immutable** cell allocated at load and kept for the module's lifetime — outside any region, shared by every `call_export` frame, read-only. Since it never participates in region scoping, it cannot hold a region-scoped value: `Shared<T>` and `&T` are rejected, as in a region result.

`static mut` is rejected: Mutable cross-frame state lives on `main`'s persistent stack instead (e.g. a `World`-style `let mut`, borrowed `&mut` per frame).

## Escape Rules

What if a region does need to reference resources from the inner? We reserved three escape routes for the need:

1. **Move-typed region.** A region may return a move value and transfer ownership to the outer scope. `Shared<T>` and `&T` are statically rejected from the result.

```rust
let rec = region { Point { x: 1, y: 2 } };   // ok: Point moves out
let h   = region { Shared(42) };              // ERROR: Shared cannot escape
let r   = region { &arr };                    // ERROR: &T cannot escape
```

Crossing the boundary is paired: the inner region forgets the moved slot (so `region_pop` will not force-free it) and the outer scope assumes ownership through its own `Drop`. There is no naked forget.

2. An effect **handler**. A value may return from a matched arm; 1) the compiler ensures for every `eff.op(..)` in the program, a matching handler is installed; 2) The handler cannot be stale at runtime for its capture cannot outlive it.

The second holds because a capture is a continuation cell (`cont`); a `cont` may only be entered through its own handler; a handler maintains a list of `cont` captured under itself; a handler lives on stack and takes care of its own lifecycle.

At last, `main()` must be pure. Every side effect including escape-carries must be handled.

```rust
effect ext { op ask(q: String) -> String }

let name = handle build() {
  return s   => s,                       // ok: s escapes outward → bound to `name`
  ext.ask q  => resume(lookup(q)),       // ok: lookup(q) escapes back into `build` at the ask site
  ext.ask _  => throw "fallback",        // ok: aborts the handle with an exception
  // missing terminator                  // ERROR: leaks continuation
};
```

Every effect arm body must terminate with `resume`, `return`, or `throw` on every path. `break` is reserved for loop bodies and is not a valid arm terminator. `throw` is itself an `<exn>` effect operation: throwing inside an arm body raises `<exn>` outward and must be caught by an outer handler (`handle` may only cover one effect, so use a separate enclosing `handle` for `exn`). `main()` is always pure.

Since an effect arm allows returning a closure, a closure must be memory side-effect-free:

- References `&T` and `Shared<T>` from an enclosing region are rejected.
- `let mut x` is rejected for non-move closures, allowed for `move |...|`, which transfers ownership.

```rust
  fn make_lookup() -> () -> Int {
    let mut keys = [1, 2, 3];
    keys[0] = 10;                 // outer can mutate
    move || keys[0]               // ok: move ownership to closure
  }

  fn bad() -> () -> Int {
    let mut keys = [1, 2, 3];
    || keys[0]                    // ERROR: outer own keys
  }
```

3. The third is not a real escape. A user may **copy** values from the inner to allow outer region access. Primitives bit-copy; move types require an explicit `.clone()`.

```rust
let n = region { 1 + 2 };                     // ok: Int bit-copies
let p = region { make_point().clone() };      // ok: explicit deep copy

region {
  let s = Shared(1);
  let f = || *s;                              // ERROR: closure cannot capture Shared
}
```

The borrow-barrier error message is: *"Borrow 'x' is live across '…'; move it into the current region or drop it before the call."*

Handler pop must recursively drop all unresumed cont cells and their snapshots. For implementation details, look into `HandlerFrame`.

How these invariants are validated (fuzz + safety oracle) is its own page: see [13. Soundness Validation](13-Soundness-Validation.md).
