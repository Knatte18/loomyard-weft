# Card 6 — budget-green-flows

**Edit:**
- `internal/gatecli#TestGateTest_PackageBudget`
- `internal/gatecli#TestGreenRunRecordPass`

**Uses:**
- `internal/gatecli#TestBudgetJudgment`

**Intent:** Cut the budget and green `tier1` tests to the wiring the `tier0` rows cannot prove (D2's package budget, D4).

- **`TestGateTest_PackageBudget`.** Its finding and notice corners are rows of `TestBudgetJudgment`:
  a touched package over its budget in both runs fails with a finding, an untouched package's time gets a notice and no re-run, an exempt package at its ceiling passes, and the re-run's targets.
  The flow keeps what only a real `go test` run through `startGate` shows:
  exit 1, the line "budget findings: <touched>; other failures: none", one tier5 run record holding one finding for the touched package and one notice for the untouched one,
  the budget re-run's launches of the touched package alone, one launch per package in `Launches`, and the record's `SlowestTests` sorted by package with each package's slowest test.
  The checks of the finding's `BudgetSec`, exempt flag, both run times and slowest test, and of the notice's kind and seconds, go.
  `Launches` and the record's `SlowestTests` come from the tier run's counter (`tierrun.go`), not from `checkBudget`, so no `TestBudgetJudgment` row can hold them.
- **`TestBudgetFindings_OverAHubsBranches`** stays as it is: each of its corners reads git ancestry of a real hub pair, so none is a row.
- **`TestGreenRunRecordPass`.** Its rows of an edit made during the run and of a moved HEAD go:
  `TestStillOnTree`'s rows `AnUncommittedChangeLeavesTheStartTree` and `AHeadWithAnotherTreeHasMoved` in `internal/gatecore/green_test.go` hold both,
  and the kept recorded-pass row walks the same record path.
  The carry into another worktree, the front identity's dirty paths, the recorded pass and the `noCarry` row stay.
- **`TestGreenRunSubtract_InertCarry`** stays: no `gatecore` row holds that a Finalize call takes an inert carry only from a run that passed on the ancestor's tree.

**ImpactSummary:** Test-only; two tier1 tests lose assertions their rows hold; every kept check reads the same records as before.
