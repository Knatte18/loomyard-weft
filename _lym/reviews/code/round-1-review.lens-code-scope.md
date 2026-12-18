```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced the diff's changes to the five "What to do" points of the Goal. The record has no `Added after Discussion` entries.

**Decisions (Goal points)**
- G1: re-run a package over its CPU cost baseline once, and stop only when the re-run is also over.
- G2: at the landing gate, a time or cost finding on a package with no changed file is a notice.
- G3: print the cost finding with enough precision that its figures differ, and name the margin.
- G4: the landing stop after a parent merge says whether the package's tests changed.
- G5: consider a tolerance or a median for the CPU cost baseline.

**Per change**
- **C1, rise text precision and margin** (`gateslot/budgetrecord.go` `RisesText`, `riseDecimals`, `riseDecimalsMost`, `measureText`, `isWhole`; the new `gateslot/budgetrecord_test.go`): traces to G3.
- **C2, CPU rise on a loaded host left unconfirmed** (`gatecli/ratchet.go` `confirmed` and `checkCosts`; `gateslot/runlog.go` `CostUnconfirmed`; `gatecli/run.go` `budgetUnconfirmed`; `gatecli/budgetdoc.go` lines 67-69; the new `budget_test.go` row and its `wantCostUnconfirmed` field): traces to G5, the tolerance for host noise, and touches G1's re-run judgment.
- **C3, `tests changed:` clause** (`gatecli/budget.go` `testsChangedOf`, `touchedDirs` and `budgetRuns`; `gatecli/run.go` `runEnd.testsChanged` and `execution.touchedTests`; `gateslot/budgetrecord.go` `BudgetLine`, `BudgetLineFacts` and `FindBudgetFindings`; `gateslot/doc.go`; `gatecli/budgetdoc.go` lines 38-39; `verifytree/verify.go` `Result.BudgetTestsChanged`, `BudgetTestsStated`, `BudgetStop` and `budgetLine`; `verifytree/doc.go`): traces to G4.
- **Forced by C3**: `gatecli/detachfixer.go` `endedBudgetOnly`, adapted to the new `FindBudgetFindings` signature. The test updates in `watchdogline_test.go`, `verify_crash_integration_test.go` and the `budget_test.go` `testsTouched`/`wantTestsChanged` rows are forced too.
- **Unrequested scope**: none. C3 also adds the clause to budget-only stops that do not follow a parent merge, such as pr-review, webster and weaver. That is the shared mechanism `BudgetStop` reaches, not a separate change.

**Per decision**
- G1: no change builds it. The base already re-ran a touched package past its cost baseline and judged `confirmed`; commit a5749f134 is an ancestor of the base. C2 narrows the same-host case only. One gap remains, below.
- G2: no change builds it, and none is needed. The base already held the untouched notice for time (1f8fe3fef) and for cost (a5749f134); both are ancestors of the base.
- G3: C1.
- G4: C3.
- G5: C2. The point says "consider", and the loaded-host rule is the response.

**Findings**

1. **MEDIUM, scope.** Location: `internal/gatecli/ratchet.go:192-195`.
   - **Summary:** G1 says "stop only when the re-run is also over". A CPU rise whose re-run ran on another machine still stands as a finding, and the re-run is never judged.
   - **Evidence:** `confirmed` keeps the rise whenever `rise.Measure == cpuMeasure &amp;&amp; rerun.host != overrun.Host`. Yet `ratchet.go:185` has already computed `second` against `rerun.host`'s own CPU baseline, so it could tell whether the re-run is also over wherever that host holds one.
   - **Why it matters:** The change description says this Goal point was "already in place" ("it is a finding only when the re-run is past the baseline too"). For a farm-placed run or re-run, the stop fires without that confirmation. The diff leaves the branch unchanged.
   - **Fix:** When the re-run host has a CPU baseline, judge the CPU rise by `secondRises` on that host. Keep it standing only when no such baseline exists. Otherwise correct the description's claim.

2. **LOW, scope.** Location: `_lym/landing/summary.md`, "Design decisions", second bullet.
   - **Summary:** The description says "The archived logs show the remaining stops on touched packages whose CPU rise persisted in a re-run on a busy host". That is the evidence for treating G5 as met by the loaded-host rule, and it carries no figures.
   - **Evidence:** No busy share or log line is quoted. At the base, nothing records a busy share for a cost-only re-run: `HostBusyShare` is set only on time notices (`budget.go:157-159`). So those logs cannot show the host was busy unless a time notice ran beside the cost re-run.
   - **Fix:** Quote the busy-share figures from the archived logs, or drop the claim and state the rule as a judgment.

Tool calls:
- `git merge-base --is-ancestor` for a5749f134 and 1f8fe3fef against the base: checks whether the base already held the cost and time untouched rules (G1, G2). The manifest showed only `git log -S`, which does not prove ancestry.

No throwaway repositories created.
