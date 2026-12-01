```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the amended board entry's goal points and to the record's `Added after Discussion` entries.

**Per change: the goal point it traces to**
1. **Recipe readings.** `shedbuild/planahead.go` adds `HoldsRow`, `WritesDiscussion` and `PlannedRows`, with a `doc.go` section and `planahead_test.go`. This traces to Delivers: the case is told by the recipe's rows, never its name, and the counts-as-planned rule follows `on_done` from the `approve_seam: plan` row and never an `on_stuck` ring.
2. **`approve_seam` named constants.** `shedrecipe/entries_bouncer.go` names the key and its two values, and `loomrecipe/names.go` `planApproveSeam` now uses them. This is forced by change 1: the new reader needs the key and its values, and the repository's rule that a name which can go stale is one named constant makes the existing literal sites switch to it.
3. **`loomrecipe.Expanded`.** Forced by changes 1 and 4: it hands the expanded embedded recipe to the battencli reader.
4. **`planAheadReader` in `battencli/dobbyreads.go`.** It sets `TaskView.PlanAhead`, adds the Warn episode and its test `TestDobbyTasks_PlanAhead`. This traces to Delivers: the readiness check and the counts-as-planned rule, refusing an entry with `ahead_of`. That refusal is D8.
5. **`RunView.AheadMarked`.** Set in `DobbyRuns`, it traces to Takes: the D6 bound counts runs whose entry carries `ahead_of`.
6. **Start step in `dobbyengine/starts.go`.** `dependenciesHold`, `startsAhead`, the bound check, `planAheadRuns`, `countsAhead`, `flight.planAhead` in `passes.go`, and `TestStartReady_PlanAhead`. This traces to Takes (the D6 bound, each admitted start counting before the next) and Delivers (a second readiness check beside the pending check, and `heldStart`'s refusal branch).
7. **View.** `view.go` (`PlanAhead`, `AtPlanAheadMax`, `Ready`, `BuildView`), `overviewdobby.go` and their tests. This traces to Delivers: the dobby view's waiting list reads the same condition. Showing the bound in the view is forced by that same point.
8. **`beam.plan_ahead`.** Covers `beamsetting.go` `PlanAheadKey`/`TaskKeys`, `dobbyengine/config.go` (spec, `checkTaskSetting`), `template.yaml`, `tasksetting.go` `LookupPlanAhead`, and the tests in `config_test.go` and `tasksetting_test.go`. This traces to Delivers: `beam.plan_ahead`, default true, through dobbyengine's per-task lookup in `tasksetting.go`.
9. **Docs and help.** `boardcli/cli.go` help text, `dobbyengine/doc.go`, the `Config`/`CheckLocalValues` doc comments, the `beamsetting` package doc, the `tasksetting.go` file header and `pattern/PATTERN-config-layers.md`. All are forced by change 8 and by changes 6 and 7, since each listed or described the per-task keys or the start condition.
10. **Tier1 tests.** `loomcli/parkedrun_integration_test.go` (new) and the `wantJudged` addition in `aheadawait_integration_test.go`. This traces to Takes: D6's tier1 criterion, writing the tier1 tests the earlier parts do not already pin.

**Per goal point: the changes that build it**
- **Title** (start a jacquard task ahead of a dependency whose plan is approved, one parked run per chain): changes 1, 4, 6 and 8.
- **Takes, D1 whole:** changes 1, 3, 4, 6, 7 and 8.
- **Takes, D8 whole:** change 4. `planned` refuses a dependency with `AheadOf`, and its test row `ADependencyCarryingAPlanAheadMarkHolds` covers it.
- **Takes, the D6 bound:** changes 5, 6 and 7.
- **Takes, the D6 tier1 tests:** change 10. The criteria it does not cover already have tests from the earlier parts:
  - `TestArmAt_ActRuleSetsAParkAsideOnlyUnderResumeParked` and `TestBattenPreRun_ResumeParked` (battencli);
  - `TestStart_ResumeParkedSetsTheParkAsideOnlyForADrivenRun` (loomcli/aheadawait);
  - `TestParkedGoto_OverRealHub`, the driver-lock rows;
  - `TestIntegrationParkedResume_ReopensTheSession`.
- **Delivers, the readiness check by rows beside the pending check:** changes 1, 4 and 6.
- **Delivers, counts-as-planned through block rows along `on_done`:** changes 1 and 4.
- **Delivers, `beam.plan_ahead` default true through `tasksetting.go`:** change 8.
- **Delivers, the view and `heldStart` reading the same condition:** changes 6 and 7.
- **Delivers, `boardengine.Dependencies.Pending` unchanged:** the diff does not touch `boardengine`, and the change 4 test asserts that Pending still lists the dependency.
- **Delivers, the tests the criteria name:** changes 4, 6, 7, 8 and 10.
- **Exports:** changes 6 and 8.
- **Added entry: "The bare 'Not for now' bullet cuts nothing" (parent).** No code is asked for, and no change narrows the scope.
- **Added entry: "The entry's 'Not for now' bullet cuts nothing" (arbiter).** No code is asked for; the full design is in scope and is built as listed above.
- **Added entry: "Discussion review accepted at round 3".** It asks for two requirements:
  - D2's snapshot wait past `respawnCap` is pinned by the earlier part's `internal/battenshed/innerrun_respawncap_test.go`.
  - The D5 step 8 Stuck way forward through `settledSegmentGuard` is covered by `internal/loomcli/settledguard_test.go`.
  
  Neither needs a change in this diff.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point and added entry is built here or by an earlier part's existing code and tests.

Tool calls:
1. One grep across `internal/battencli`, `internal/loomcli` and `internal/battenshed` for test names. I needed to confirm whether the earlier parts already have tests for the D6 tier1 criteria that change 10 does not cover, and for the round-3 entry's two requirements. My context held only the file list for these tests, not their names.
