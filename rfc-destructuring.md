# RFC: Destructuring

Abrase allows destrcuting data structures.

```rust
type Pt = { x: Int, y: Int, z: Bool }
let p = Pt { x: 1, y: 2, z: true };

// Record: omit z without '..'?
let Pt { x, y } = p;  // Error or OK?

// Tuple: support rest pattern?
let (a, .., b) = (1, 2, 3, 4);  // Should this work?
```

```rust
let Pt { x, y, z } = p;       // ✓ All fields explicit
let Pt { x, y, .. } = p;      // ✓ Partial with rest
let Pt { x, y } = p;          // ✗ Error: missing z
let Pt { x, y: b } = p;       // ✓ Rebind field y to b
```

```rust
let (a, b) = (1, 2);          // ✓ Exact match
let (a, ..) = (1, 2, 3);      // ✓ Head + rest
let (.., b) = (1, 2, 3);      // ✓ Rest + tail
let (a, .., b) = (1,2,3,4);   // ✓ First + rest + last
let (a, _, c) = (1, 2, 3);    // ✓ Wildcard for middle
```

```rust
let [a, b] = arr;             // ✓ Exact length
let [a, ..] = arr;            // ✓ Head + rest
let [a, .., b] = arr;         // ✓ First + rest + last
```

## Typing Rules

```rust
Pattern: Pt { f1: P1, f2: P2, ..., fk: Pk }  or  Pt { f1: P1, .., fk: Pk }
Type: Pt has fields {f1: T1, f2: T2, ..., fn: Tn}

Case 1: All fields listed (k == n)
  ✓ Valid if each pattern Pi matches type Ti

Case 2: With rest (k < n and has ..)
  ✓ Valid if each pattern Pi (i <= k) matches type Ti
  ✓ Rest (..) matches remaining fields (ignored)

Case 3: Incomplete without rest (k < n, no ..)
  ✗ ERROR: missing fields
```

```rust
Pattern: (P1, P2, .., Pm)  or  (P1, P2, P3)
Value: tuple/array of length n

Exact match (no ..): k == n
  ✓ Valid

With rest (..): k < n or .. at any position
  ✓ Valid
  ✓ .. matches zero or more elements
```

## Evaluation

```rust
let Pt { x, y, .. } = point
⟹
  x := point.x
  y := point.y
  (remaining fields dropped)

let (a, .., b) = (1, 2, 3, 4)
⟹
  a := 1
  b := 4
  (2, 3 matched by .., discarded)
```

## Test Cases

**Record:**
- ✓ `let Pt { x, y, z } = p;` — all fields
- ✓ `let Pt { x, .. } = p;` — partial with rest
- ✓ `let Pt { x, y: b } = p;` — rebind
- ✗ `let Pt { x, y } = p;` — missing z (when Pt has z)

**Tuple:**
- ✓ `let (a, b) = (1, 2);` — exact
- ✓ `let (a, ..) = (1, 2, 3);` — head + rest
- ✓ `let (.., b) = (1, 2, 3);` — rest + tail
- ✓ `let (a, .., b) = (1, 2, 3, 4);` — first + rest + last

**Mixed:**
- ✓ `let (Pt { x, .. }, id) = (p, 42);` — record in tuple
- ✓ `let Pt { coords: (x, y), .. } = rec;` — tuple in record

## Implementation Notes

**Moving vs. Borrowing**: Destructuring a non-Copy value will move the fields out of the original struct, making it unusable. To avoid this, destructure a reference instead: `let User { name, .. } = &user`;
