# 13. Soundness Validation

We do not prove the memory-safety and type invariants (see [05. Memory Safety](05-Memory-Safety.md)) formally; we triangulate them with four mechanisms. All are 0-dependency and deterministic per seed.

- **Invariant fuzz** (`mem_safe_fuzz`): random well-typed programs must run with `heap_live_count() == 0`, no panic, and the correct value. Covers the region × Shared × record × variant × effect × loop × closure interaction space.
- **Metamorphic fuzz** (`fuzz_metamorphic_equiv`): a program and its semantics-preserving rewrite (wrap-in-region, identity-closure, `+0`, match-bind, parens, …) must agree, and both must leave the heap clean — no value oracle needed.
- **Rejection fuzz** (`rejection_fuzz_tests`): the dual side. Every generated *illegal* program (escape-barrier, ownership, loop/handler scoping, type, grammar — including `&T` escaping a region) must be rejected. A generated program that compiles is a soundness hole.
- **Safety oracle** (`safety.rs`): a Polonius-style fixpoint rule engine over `escape / ownership / closure / rc` facts. It is **frozen, test-only, and not in the compile path**. The rules are the spec; from a program's facts it derives `violations` plus `must_forget` (the rc-cleanup obligation — analysis says forget, codegen didn't = leak). Key rules: a closure's escape transitively escapes its move-captures; a move handle consumed twice is `double-move`. A small AST→Facts extractor (`safety_oracle_tests`) covers region / let / closure / `&` / static-mut / multi-module / escaping-aggregate. Run it when adding a feature to check the rc + region + escape barrier still holds.

Division of labor: fuzz exercises a random distribution and pins specific past bugs; the oracle is a single declarative source of truth that *locates* suspects (it over-approximates), runtime traces *confirm* them. Handle-tag consistency (`ABRASE_HEAP_CHECK=1`) sweeps for UAF.

These catch leaks (missing `must_forget`), use-after-free (handle-tag sweep), and escape-barrier holes — but they are **evidence, not proof**.
