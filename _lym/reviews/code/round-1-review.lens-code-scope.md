```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's `## Goal` points and to the record's `Added after Discussion` entries.

**Per change:**
- **C1, `internal/stopclass/stopclass.go`** (the `Class` constants, `Level`, `Verdict`, `BoundUnlimited`, `Decision`, `table`, `Settle`): traces to Goal "Delivers" (the leaf package, one class constant per D2 row, the one function read in D2's order, lym's bound per class held here) and to Goal "Exports". D2 has 16 rows and there are 16 `Class` constants. `BoundUnlimited` is not named in Exports. It is forced, because `Decision.Bound` needs a value for the two rows whose bound has no limit.
- **C2, `internal/stopclass/doc.go`**: forced by C1, since the package needs its package doc.
- **C3, `internal/stopclass/stopclass_test.go`**: traces to the record's D2 acceptance criterion, a tier0 grid over every class, each level and halts one to three, with no `operator` at `false`. It is also forced by C1.
- **C4, `internal/stopclass/leaf_enforcement_test.go`**: traces to Goal "Delivers" (standard library only) and to the same acceptance criterion.
- **C5, `internal/stopclass/testmain_test.go`**: forced by C1/C3 under `PATTERN-test-isolation`, which asks for `tmuxkit.Main` in every test package.
- **C6, `pattern/PATTERN-leaf-packages.md`, the new `internal/stopclass` section**: forced by C1. That PATTERN entry lists each leaf package's closed import set, and the record's Constraints name it.

**Per decision (Goal point or added entry):**
- **Goal "Takes"** (D2's table and its order, nothing from another part): C1. The package imports `fmt` only.
- **Goal "Delivers"**: C1, C2, C4, C6. The driver rows and the `settle: orch` hand-back are left to `driver-settles-stops`, as the entry says, and no change makes them.
- **Goal "Exports"**: C1. The signature `Settle(class Class, level Level, haltsAtRow, lymSettles int) Decision` matches, `Decision` has `Verdict` and `Bound`, and the `Level` strings are `"false"`, `"true"` and `"unattended"`, the same strings `beamsetting` and `dobbyengine` hold.
- **Added entry (parent, F37)**, about stop identity, counting entry-less stops and the stop record: no change builds it. It amends D3 and D7, which the board entry assigns to the driver part (`sheddriver`, `shedrun`, `shedengine`) and not to this part. Its absence here is correct.
- **Added entry (arbiter, F37 answered by D3/D7)**: no change builds it, for the same reason.

**Findings:** none. Every change traces to a Goal point or is forced by a traced change. Every Goal point of this part is built, and neither added entry is this part's work.

Whether each row's bound matches its lym-column cell (the zero bounds on stale build, the two escalations, landing and unnamed) belongs to the correctness lens and the handler's cell-by-cell check, not to scope.

Tool calls: none.
