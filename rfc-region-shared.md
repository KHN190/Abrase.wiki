# RFC: Region-Scoped `Shared<T>`

## Constraints

This RFC closes the cycle gap **without a collector** via three constraints — region exit becomes a bulk force-free barrier. A region also makes runtime resources lifetime structured and visible.

**§1. Strict Move/Copy default.** `@share` is valid only when the bound type is `Shared<T>`. All other `@share` uses are a typeck error.

**§2. Closures may only Move/Copy captures.** Capturing a `&T` reference is rejected — closures can outlive the borrow site.

```rust
let r = &x;
let c = |y: Int| { r };   // ERROR: closure cannot capture reference 'r'
```

**§3. `Shared<T>` is region-scoped.**

3.1 — `Shared(...)` must be inside a `region { ... }` expression.
```
let s = Shared(1);                       // ERROR: outside region
region { let s = Shared(1); }            // OK
region cache { let s = Shared(1); }      // OK
```

3.2 — Internally, type system tracks region label: `Shared<T> @ r` (not user-visible syntax). Two `Shared`s from different regions are typeck-incompatible; references can't cross regions. User syntax: only `region r { ... }` expression.

3.3 — Region exit force-frees every `Shared` allocated inside, regardless of rc. Typeck guarantees no live reference escapes, so this is sound.

## Known gaps (current phase)

- **§5 closure same-region Shared capture** — currently over-strict (rejects all Shared captures). Safe relaxation requires closure types to carry "captures Shared from region R" info so §3.2 can reject closure values that would escape R. Deferred to full type-level region labels.

## Ownership map

| Type | Ownership | Cycle risk |
|---|---|---|
| scalars, `&T` | Copy | none |
| String / record / variant / array | Move (Copy if all fields Copy) | none |
| Closure value | Move | none (§2 restricts captures) |
| `Shared<T>` (in `region r { ... }`) | Share | bounded by region |

## Alternatives considered

- Rust-style `Rc<T>` only — users own cycle breaking via `Weak`. Doesn't fit "no leaks".
- Tracing GC — incompatible with AOT.
- Linear types only — too restrictive for caches / observer lists.
