```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. Trace each change in the diff to the decision record's goal points, and check every goal point is built.

**Per change → decision**
- `gateslot/config.go` adds `PackageBudgetSec`, `PackageBudgetExempt`, `BudgetExemption`, `budgetExemptionFile`, the two key constants, the `ConfigSpec` Guard entries, `decodeBudgetExemptions` (refusals and the ignore warning), and `config_test.go`, `template.yaml` and the `gateslot/doc.go` lines. Traces to D1 and its template-comments deliverable.
- `gateslot/config.go` adds `PackageBudgetExemptKeyName`. Forced by D5's droppable notice naming the key in full (`budget.go:192-193`).
- `gateslot/config.go:543-551` adds `Config.PackageBudget`. Traces to **none**. Exports lists only `BudgetLine`, the two keys and the `RunRecord` fields, and nothing calls this method.
- `gatecli/counters.go` adds `PackageTimes` and `observeBudget`, plus the `packageTimes` field and its wiring in `tierrun.go`. Traces to D2.
- `gatecli/budget.go` adds `budgetPolicy` and `newBudgetPolicy` (copies, temp checkout, 0 off, droppable). Traces to D1, D2 and D5.
- `gatecli/budget.go` adds `judgeBudget`, `rerunTime`, `slowestTests` and `noticeLine`. Traces to D3, D4 (finding content) and D5.
- `gatecli/budget.go` adds `checkBudget`, `budgetRerun`, `budgetRerunVoid`, `narrowToPackages` and `rerunInSlots`. Traces to D3.
- `gatecli/budget.go` adds `rerunOnOwnSlots`, and `farmroute.go:157-160` changes to call it. Traces to D3, but **departs** from what D3 asks (finding 1).
- `gatecli/budget.go` adds `touchedPackages`, `touchedDirs` and `owningPackageDir`. Traces to D3's touched set.
- `tierrun.go` refactors `runModules`, `moduleOf` and `packageDir`. Forced by `narrowToPackages` and `touchedPackages`.
- `gatecli/budget.go` adds `budgetRuns`, and `run.go` adds `runEnd.budget`, `budgetOnly` and `budget.printLine` at both exits plus `othersStand` on lints. Traces to D4 gate side: the budget line on every result holding a finding, and the budget-only class.
- `gateslot/runlog.go` adds the `RunRecord` fields `BudgetFindings`, `BudgetNotices` and `BudgetRerun`. Traces to D3 and D4.
- `gateslot/runlog.go` adds `BudgetLine`, and `watchdogline_test.go` gains round-trip rows. Traces to Takes.
- `gateslot/runlog.go` adds `BudgetFindingLine`, `budgetSource` and the `WithoutBudgetLines` widening. Traces to D4's own line form, kept away from the fixer. The `NamedFailedTests`/`FailedTests` assertions trace to D4 too.
- `gateslot/runlog.go` exports `BudgetWayForward`. Traces to D4's way forward. The constant is exported but read only inside `gateslot`, which is extra exported surface the Exports line doesn't list (finding 2).
- `gatecli/report.go` and `report_test.go` add `droppable_exemptions`. Traces to D5.
- `gatecli/doc.go` adds the "Package time budget" section, the line beside the tier rerun and the report lines. Traces to the gate package doc deliverable.
- `PATTERN.md` and `pattern/PATTERN-test-speed.md`. Trace to the PATTERN rule and background deliverable.
- `budget_test.go` (tier0 judgment) and `budget_integration_test.go` (tier1). Forced by D1–D5's acceptance criteria.
- `_lym/landing/summary.md` rollout section. Traces to D6.

**Per decision → changes**
- **Takes:** `BudgetLine` with the round-trip rows in `watchdogline_test.go`.
- **D1:** `config.go`, `template.yaml`, `config_test.go` and the `gateslot` doc.
- **D2:** `counters.go`, `budgetPolicy.off`, the `checkBudget` guards and the carried path (which never reaches `checkBudget`).
- **D3:** all of `budget.go`'s re-run and touched-set code, `run.go:795` and `farmroute.go`. The farm-lease requirement is built differently from what D3 asks.
- **D4 gate side:** `BudgetFindingLine`, the `RunRecord` fields, `budgetOnly` and `budgetRuns`/`BudgetLine`.
- **D5:** `newBudgetPolicy` droppable, `judgeBudget` and `report.go`.
- **D6:** the summary's Rollout section.
- **PATTERN rule and background, template comments, gate package doc:** all present.
- **Added after Discussion entries:** none in the record.

**Findings**

1. **BLOCKING, `decision`.** Location: `internal/gatecli/farmroute.go:157-160`, `internal/gatecli/budget.go:353-360`. D3 asks the budget re-run after a farm attempt to hold "its farm attempt's lease, which the gate keeps until the re-run ends instead of releasing it with the attempt". The diff calls `release()` first and then takes fresh local slots through `rerunOnOwnSlots` (`e.pool.AcquireSlots`), which adds a slot holder and a slot wait that D3 rules out.
   - Evidence: decision-record.md:55-57 (D3) and Delivers line 6 ("which `runFarm` keeps until the re-run ends"); farmroute.go:157-159; budget.go:353-358.
   - No `Pattern-Departure:` trailer covers it. The only justification is the change description's "Design decisions" bullet (summary.md). It cites `FarmLease.Run`, which `internal/gateslot/farmlease.go:112` documents as "The lease is over once Run returns".
   - The departure needs a ruling from the run's parent; the fixer cannot settle it.

2. **LOW, `scope`.** Location: `internal/gateslot/config.go:543-551`. The exported `Config.PackageBudget` traces to no goal point. The Exports line lists only `gateslot.BudgetLine`, the two config keys and the `RunRecord` budget fields. Nothing in the tree calls it: `budgetPolicy.budgetOf` (`budget.go:70-75`) does the same lookup. Yet `gateslot/doc.go` (hunk at line 280) and summary.md ("`Config.PackageBudget` returns a package's budget") both advertise it.
   - Evidence: the earlier grep for `PackageBudget(` found only its definition, at `internal/gateslot/config.go:545`.

3. **NIT, `scope`.** Location: `internal/gateslot/runlog.go` (the new `BudgetWayForward` const). The constant is exported though only `gateslot`'s own renderers read it, and Exports does not list it.
   - Evidence: the earlier grep for `BudgetWayForward` found no use outside `internal/gateslot/runlog.go`; the hits in `shedengine`, `shedbuild`, `loomcli` and `battencli` are a different, unrelated field of the same name.

Tool calls:
- `grep` for the `invocation` struct in `internal/gatecli/tiers.go`. My context lacked its fields, which I needed to tell whether `narrowToPackages` drops D3's selection state such as filters and watch skips. It holds only `dir` and `targets` for Go, plus dotnet-only `terms` and `partial`, so nothing of D3's selection is dropped.

Throwaway repositories created: none.
