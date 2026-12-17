```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its siblings, tests, docs and cross-references.

Sets left unchecked: none.

LOW: `internal/configreg/configreg_test.go`, the new table `TestModules_RowsRegisterTheirReinterpretation` (F6). A sibling check of the same shape stays outside the table. `TestLookup_BatcherRetiresActiveAndChecksEveryProfile` (lines 79-85) asserts for `batcher` exactly what a table row asserts: one `Reinterpretations` entry, its literal ID and a non-nil `Rewrite`. It also checks the load check, so only that first assertion could move, as a `{"batcher", "batcher-active-retired"}` row. F6 named only orch, loom and drift.

Everything else agrees:
- **F1 and F3:** the comments in `reinterpret.go`, `doc.go`, the test's doc comment and `_lym/landing/summary.md` all state the narrower long-option rule and the leave-whole behaviour. The trial report's preamble and the research index entry say only that a `{skip_file}` argument is removed, which still holds for the trial's form.
- **F2:** the other `{command: ...}` way forward (`config.go:405`) is for an undeclared step, where writing the whole step is right.
- **F4 and F5:** no "every drift run" or "drift migration" wording is left in the searched code, docs or summary.

Tool calls:
1. Grep over `internal`, `docs`, `tools`, `contracts` and the summary for long-option, whole-step, "every run", "drift migration" and registration-test wording, plus the trial report preamble and index entry. My context did not hold those search results or those two passages.
2. Grep of `Reinterpretations` in test files, to find the other registration checks. My context showed only part of `configreg_test.go`.
3. Read `configreg_test.go` lines 72-87, the batcher test, which my context had not shown.

I created no throwaway repositories.
