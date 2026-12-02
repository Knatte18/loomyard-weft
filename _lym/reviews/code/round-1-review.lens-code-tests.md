```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour, find the test that would catch its break; also check the tests for economy.

**Critical behaviours and the tests that pin them**

| Behaviour | Pinning test |
|---|---|
| The budget line round-trips through `FindBudgetFindings`, naming each package once, sorted, with `none` or `stand` | `TestWatchdogLine` rows "the rendered line names each package once, sorted" and "the rendered line beside another failure" (watchdogline_test.go:105-106) |
| A finding line in a failure report is never read as a failed test by the flaky-rerun parsers | `TestWatchdogLine`, the `NamedFailedTests` / `FailedTests` assertions (watchdogline_test.go:119-131) |
| `WithoutBudgetLines` drops indented finding lines, so a cold fixer never sees one | `TestWatchdogLine`, `withBudget` (watchdogline_test.go:131-134) |
| Judgment: lower of two times, killed re-run keeps the first time, failing re-run test plus the first time's finding, cached unmeasured, failed package not judged, sum over two commands, droppable only on an un-narrowed `finalize` call | `TestBudgetJudgment` (budget_test.go:654-811) |
| A budget-only result fails with exit 1 and `budgetOnly` set; a mixed one is not budget-only | `TestBudgetJudgment` exit, budget-only and failures assertions (budget_test.go:805-808) |
| End to end on a real `go test` tier: touched package fails, untouched gets a notice and no re-run, one record per tier run | `TestGateTest_PackageBudget` (budget_integration_test.go) |
| Re-run measurements kept out of `Launches`, so `lym gate report` sums count the first run alone | **none**: the integration test checks only `record.BudgetRerun`, never `record.Launches` (budget_integration_test.go:112-118) |
| A mixed result's budget line says `other failures: stand`, carried from `tierResult.budgetOnly` through `report` → `runEnd` → `budgetRuns.add` | **none** in gatecli: only the `none` form is checked end to end (budget_integration_test.go:89); the `stand` form is checked only at the renderer in gateslot |
| A farm attempt's budget re-run (`runFarm` → `checkBudget` with `rerunOnOwnSlots`, and `rerunAfterFarm`) | **none**: both are only reached on a farm route, and no farm test runs a budget |
| Both new keys are `Guard`-classified, so a run's agent cannot lift its own package's budget | **none**: no test reads the categories of `package_budget_sec` / `package_budget_exempt` |
| Config load refusals and the warning on an entry at or under the default | `TestLoadConfig` rows (config_test.go:321-337) and `TestLoadConfig_DropsIgnoredEntriesWithAWarning` subtest (config_test.go:818-833) |
| Run record round-trip of the new fields | `TestWriteRunRecord` (runlog_test.go:41-46) |
| `lym gate report` lists droppable exemptions, newest time, with slug and since filters | `TestGateReport` (report_test.go) |

**Findings**

1. **MEDIUM**, `design`, `internal/gatecli/budget_integration_test.go:112`
   Nothing would catch re-run launches leaking into `Launches` and corrupting `lym gate report` sums.
   Evidence: `budgetRerun` sets only `result.record.BudgetRerun` (budget.go:263), and the integration test asserts `BudgetRerun` but never that `record.Launches` holds each of the three packages once, from the first run alone.

2. **MEDIUM**, `design`, `internal/gatecli/budget.go:460`
   No test drives a mixed result to a closing `budget findings: …; other failures: stand` line in gatecli.
   If `budgetOnly` stopped reaching `runEnd`, a mixed result would print `other failures: none` and be read as budget-only downstream, losing the test failure's rerun and fixer path.
   Evidence: `budgetRuns.add` (budget.go:460-468), `report`'s `runEnd` (run.go:937-940); `TestBudgetJudgment` checks only `tierResult.budgetOnly` (budget_test.go:805), and the integration test checks only `none` (budget_integration_test.go:89).

3. **MEDIUM**, `design`, `internal/gatecli/farmroute.go:157`
   No test covers the farm route's budget re-run, neither `rerunOnOwnSlots` after a farm verdict nor `rerunInSlots` in `rerunAfterFarm`.
   Evidence: farmroute.go:157-159 and :222. No farm test configures `package_budget_sec`; only `budget_integration_test.go` and `budget_test.go` reference the budget.

4. **LOW**, `design`, `internal/gateslot/config.go:274`
   No test pins the `Guard` classification of the two keys, so a reclassification that lets a task layer exempt its own package would pass.
   Evidence: config.go:274-275; config_test.go has no category assertion for either key.

5. **LOW**, `consistency`, `internal/gatecli/budget_integration_test.go:560-571`
   The test asserts the wording of human-read lines, which the record assertions below it already cover.
   The lines are the re-run announcement ("running it once more alone with the test cache off"), the notice ("the change touches no file of it, so it passes") and the finding ("in its re-run, over its budget of 1s, the default; slowest tests: TestSlow ").
   Those same facts are pinned on `record.BudgetFindings`, `record.BudgetNotices` and `record.BudgetRerun` (lines 580-602).
   The machine-read budget line at :572 should stay.
   Evidence: budget_integration_test.go:560-571 against :580-602.

No narrow test the diff adds could fold into an existing broad one; `TestBudgetJudgment` is already one table. No test is tautological: expected values are literals, and the first-run input goes through the real counter. No assertion of a test at the review base is loosened: watchdogline_test.go and runlog_test.go only add rows and fields.

Throwaway repositories created: none.

Tool calls:
- grep config_test.go for category assertions and the gatecli tests for `BudgetRerun` / `.Launches`: my context did not show whether any test pins the keys' guard category or the separation of `Launches`.
