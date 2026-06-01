# 13. Soundness Validation

Abrase has no garbage collector. Memory is freed by reference counting and by
region cleanup (see [05. Memory Safety](05-Memory-Safety.md)). So a bug shows up
as a **leak** (something never freed), a **double-free / use-after-free** (freed
twice or used after free), or a **wrong value**.

We do not have a mathematical proof that these never happen. Instead we try very
hard to *catch* them, four ways. All four are tiny, dependency-free, and give the
same result every run.

## 1. Random programs that must stay clean (`mem_safe_fuzz`)

Generate random but valid programs, run each, and check three things:
the heap is empty at the end (nothing leaked), it didn't crash, and the answer is
correct. This mixes regions, records, closures, effects, loops — the combinations
where bugs hide. Numbers are checked against Rust's own math (e.g. divide-by-zero
gives infinity for floats, traps for ints).

## 2. Two ways to write the same thing (`fuzz_metamorphic_equiv`)

Take a program, then rewrite it into an equivalent form (wrap it in a region, put
it in a closure, add `+0`, …). The two versions must give the same answer and
both leave the heap empty. We don't need to know the expected answer — only that
equivalent programs agree.

## 3. Bad programs that must be rejected (`rejection_fuzz_tests`)

The opposite side: generate programs that break the rules (a borrow escaping its
region, using a value after it moved, type errors, …) and check the compiler
*refuses* them. If a bad program compiles, that's a hole — exactly where unsafe
code sneaks in.

## 4. A rule checker used only in tests (`safety.rs`)

A small, frozen rule engine that models the memory rules (what may escape a
region, who owns what, when a closure drags its captured values out). Given a
program it reports two things: rule violations, and which values the generated
code *must* remember to free. It is **not** part of the compiler and never runs
in production — we run it when adding a feature to double-check the region/borrow
rules still hold. It points at suspects fast; the real run (with traces) confirms
them.

## How they divide the work

Fuzz throws many random cases at the real interpreter and pins specific past bugs.
The rule checker (#4) is one clear list of rules to reason against — it tends to
over-warn, so a runtime trace decides. A per-instruction tag sweep
(`ABRASE_HEAP_CHECK=1`) watches for use-after-free.

Bottom line: these catch leaks, double-frees, and escape bugs well — but they are
**evidence, not a proof**. (Even Rust splits these: its borrow checker is one
tool; its real soundness proof is a separate, much larger effort.)
