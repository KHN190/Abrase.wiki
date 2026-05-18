# 5. Ownership & Lifecycle

Memory management is crossed by ownership and lifecyle. The first is addressed by Rust-like borrow, move, share; the later is enforced by Region with a few restrictions.

Every value has one of three ownership modes, inferred from its type. Primitives (`Int`, `Float`, `Bool`, `Char`, `Unit`) are **copy** — bitwise duplicated at every use, source stays live. Strings, arrays, records, variants, and closures are **move** — ownership transfers at assignment or call, source is invalidated. `Shared<T>` is **share** — ref-counted, the handle itself moves but the underlying slot is shared.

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

## Borrows

`&T` is a raw pointer scoped to a `region` block. It does not affect refcount — validity is enforced entirely at compile time. `fn` bodies and handler arm bodies are implicitly regions.

```rust
fn summarize(xs: &Array<Int>) -> Int { ... }

let arr = [1, 2, 3];
region {
  let total = summarize(&arr);  // borrow; no refcount change
  println("{total}");
}
// arr still owned here
```

Reference rules inside a region: many `&T` XOR one `&mut T` XOR move — these cannot coexist on the same value.

Statement-position blocks and loop bodies are **escape-barrier** regions: no reference may leave them.

## Regions

A region is a lexical lifetime scope. On entry the VM calls `region_push`, which opens a new allocation scope — every subsequent `Alloc` is recorded in a per-region slot list. On exit the VM calls `region_pop`, which iterates that list and calls `force_free` on every slot in it.

**Force-free** bypasses refcount entirely. A normal `Drop` decrements rc and only reclaims when rc reaches zero. `force_free` reclaims immediately regardless of rc. This is safe because the typechecker has already proven that no live reference to any slot in the region escapes the region boundary — so no other owner can observe the reclamation.

```rust
region {
  let a = Shared(1);
  let b = a.clone();    // rc = 2; b is a second handle to the same slot
  println("{*b}");
}
// region_pop: force_free the slot — rc=2 is ignored, slot is gone
// a and b are both invalidated; any stale handle would trap on access
```

Regions compose: inner regions are pushed and popped before the outer region pops. A slot is always freed by the innermost region it was allocated in.

```rust
region outer {
  let x = Shared(1);
  region inner {
    let y = Shared(2);
  }              // region_pop inner: force_free y
}                // region_pop outer: force_free x
```

Implicit regions (no user syntax):

* `fn` body — push on entry, pop on return
* handler arm body — push on arm entry, pop after `resume` or arm exit
* statement-position block, loop body — **escape-barrier**: push/pop as above, but typeck additionally rejects any reference that would outlive the block

## Shared\<T\> and Refcount

Only `Shared<T>` is ref-counted. `Shared(x)` creates a slot with rc=1. `.clone()` increments rc. Moving a handle transfers ownership without changing rc. `Drop` decrements rc; at zero it cascades to owned children then frees the slot.

`Shared(x)` must appear inside a `region { ... }` block. At region exit, every `Shared` allocated inside is force-freed regardless of rc — typeck guarantees no live reference escapes, making this sound.

Heap slots are generation-tagged: any stale handle that survives a free will trap on access.

## Escape Rules

Not all values are bound to the region they were allocated in. **Move-typed values** (records, strings, arrays, closures) may freely escape via `break`, `return`, or effect carry-out. When this happens, the compiler emits `region_forget(slot)` before the region pops, removing that slot from the force-free list so the value survives under the caller's ownership.

`Shared<T>` and `&T` are different: they are statically rejected from every escape path. All the entries below are **compile errors**, not runtime leaks.

| Type | Rejected escape path |
|---|---|
| `Shared<T>` | Region result value (tail expr / `break` / `return`) |
| `Shared<T>` | Closure capture from an enclosing region |
| `&T` | Live at region exit |
| `&T` | Live at loop body exit (`for`, `while`, `loop`) |
| `&T` | Live at any effect operation call site |
| `&T` | Closure capture (closures have no region to anchor to) |
| `let mut` binding | Closure capture (mutation must go through the `state` effect) |

```rust
// move value escapes fine — region_forget emitted, caller owns it
let rec = region { Point { x: 1, y: 2 } };   // ok

// Shared and &T are rejected
let h = region { Shared(42) };                // ERROR: Shared cannot escape region

region {
  let s = Shared(1);
  let f = || *s;                              // ERROR: closure cannot capture Shared 's'
}

region {
  let view = &arr;
  for _ in items { use(view) }               // ERROR: borrow 'view' live across loop exit
  eff.op(x);                                 // ERROR: borrow 'view' live across effect op
  let f = || view[0];                        // ERROR: closure cannot capture reference 'view'
}

let mut counter = 0;
let f = || counter + 1;                       // ERROR: mutable binding 'counter' cannot be captured by a closure
```

The borrow-barrier error message is: *"Borrow 'x' is live across '…'; move it into the current region or drop it before the call."*

Handler arm bodies are implicit regions. A `&T` originating outside the handler cannot cross into an arm body — data must travel through `resume` arguments and effect operation return values. If an arm exits without calling `resume`, the suspended function's live references are dropped.
