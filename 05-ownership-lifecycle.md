# 5. Ownership & Lifecycle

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

When a value legitimately escapes a region — a `break` value, a `return`, or an effect carry-out — the compiler emits `region_forget(slot)` before the pop. This removes the slot from the region's list so it is not force-freed. The escaping value then lives under the caller's ownership.

Implicit regions (no user syntax):

* `fn` body — push on entry, pop on return
* handler arm body — push on arm entry, pop after `resume` or arm exit
* statement-position block, loop body — **escape-barrier**: push/pop as above, but typeck additionally rejects any reference that would outlive the block

## Shared\<T\> and Refcount

Only `Shared<T>` is ref-counted. `Shared(x)` creates a slot with rc=1. `.clone()` increments rc. Moving a handle transfers ownership without changing rc. `Drop` decrements rc; at zero it cascades to owned children then frees the slot.

`Shared(x)` must appear inside a `region { ... }` block. At region exit, every `Shared` allocated inside is force-freed regardless of rc — typeck guarantees no live reference escapes, making this sound.

Heap slots are generation-tagged: any stale handle that survives a free will trap on access.

## Borrow Barrier

No `&T` originating outside a handler block may be live at an effect-op call site. Data must flow through `resume` arguments and effect operation return values.

```rust
region outer {
  let view = &data;
  handle compute() {
    my_effect.op => { use(view); resume(()) }  // ERROR: view crosses suspension point
  }
}
```

Handler arm rules: `resume` is multi-shot; the continuation lives in the arm's region and can be re-entered multiple times. The arm can hold local state across resumes. If the arm exits without `resume`, the suspended function's live references are dropped.
