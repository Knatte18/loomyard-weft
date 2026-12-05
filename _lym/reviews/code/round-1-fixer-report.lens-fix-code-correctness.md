```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's code changes (`NewUndoCleanGate`, the `describeEntry` rewiring, the moved and added tests).

Findings:

1. **LOW** — `internal/shedrecipe/entries_describe.go`, the loop replacing the `clean` entry's `Gate` with `loomshed.NewUndoCleanGate`.
   - Nothing tests this wiring. The only test of the undo text is `TestUndoCleanGate`, which calls `NewUndoCleanGate` directly.
   - If the replacement loop were deleted, every test would still pass and the Describe lead would again be told to commit, which is the original F1 defect.
   - Evidence: the grep shows `NewUndoCleanGate` and `Never commit` only in `cleangate_integration_test.go`.
   - A row or assertion in a shedrecipe test on the Describe constructor, checking that the clean entry's findings say "Never commit", would close it.
   - It is LOW because the loomshed test pins the text. The review's own fix named only that test, and the deleted-loop break is cheap to repeat.

Checked and found correct:
- **Gate flow:** a clean tree returns `Passed` unchanged. If the first git read fails, the error comes back wrapped. A dirty tree gets the undo text with paths joined by ", ".
- **Gate wiring:** the `clean` entry only had its `Gate` replaced. Its `Final`, `Forked`, `Attempts` and `PassOnCap` are kept, and `resolveGateEntry` sets `Final` only for the red-first gate. With no `gates` key `gate` is nil, so the loop does nothing, and `env.WorktreeRoot` was already validated by `requireAbsRoot` inside gate resolution.
- **Cloned slice:** the `slices.Clone` keeps the resolved spec from being mutated.
- **Moved test:** the Describe gate-order subtest in `TestDarnVerifyBudget` is the old body moved unchanged. `reflect` and `shedrun` are still used in `recipe_test.go`.
- **Red-check:** the fixer's red-check showed `TestUndoCleanGate` fails when the text is wrong.

Not an error, noted only: `NewUndoCleanGate` runs `git status` twice on a failing tree. If the tree turned clean between the two reads, the findings would list no paths. That window is negligible.

Tool calls (1):
1. `grep` for `Never commit`, `NewUndoCleanGate`, `Commit each one` in `*_test.go`, plus `final` in `entries_gate.go`. My context lacked any view of other tests that cover the Describe wiring, or of which gates set `Final`.

No throwaway repositories created.
