# Relevant files

- `internal/gatecli/counters.go` `goJSONCounter`, `observePackage`, `observeTest`, `Launches` — parses `go test -json`, records package elapsed and per-test failures
- `internal/gatecli/tierrun.go` `finishTierRun`, `emptyTierFailure` — the tier run's verdict assembly where a budget finding joins
- `internal/gatecli/farmattempt.go` `runFarmAttempt`, `farmRunRequest` — a farm tier run feeds the same counter caller-side
- `internal/gateslot/runlog.go` `RunRecord`, `PackageLaunch`, `WriteRunRecord` — the gate run record that gains the finding and notices
- `internal/gateslot/config.go` `PlanTier0BudgetSec` — the gate config, its validation and its `ConfigSpec` categories
- `internal/gateslot/template.yaml` — the gate template where the two keys and their comments go
- `internal/gatecli/report.go` — `lym gate report`, which gains the droppable-exemption lines
- `internal/gatecli/cardfixer.go` — the card gate's cold fixer, which a budget-only failure must not reach
- `internal/verifytree/verify.go` — the row gates' verify, which withholds a fixer from an unjudged result and must do so for a budget-only one
- `internal/landingshed/verifygate.go` `rerunTestFailure` — the landing verify's flaky rerun, which must skip a budget-only result
- `internal/gatecli/only.go` `withOnlyTests` — `//lym:only` holds tests back from other keys, why droppable notices come only from Finalize
- `internal/configengine/config.go` — unknown keys warn rather than refuse, and the warning names a reconcile that removes them
- `pattern/PATTERN-test-speed.md` — the test-speed pattern the budget joins
- `internal/pattern/check.go` `MaxEntryTextChars` — the cap on a PATTERN entry's rule text
