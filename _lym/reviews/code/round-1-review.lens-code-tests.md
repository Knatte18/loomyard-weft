```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I name the test row that pins it, or none.

**Per behaviour, the pinning test**
- `dependenciesHold`/`heldByEntry`: a plan-ahead task is no longer held by its pending dependency. Pinned by `TestStartReady_PlanAhead` rows "ATaskThePlanAheadCheckAdmits…" and "ATaskTheCheckDoesNotAdmit…".
- Start-step bound counting listed runs with `AheadMarked` or `DependencyPending` (`countsAhead`): pinned by "RunsWhoseEntriesCarryAPlanAheadMark…" and "AMarkedRunThatTakesASlot…".
- `countsAhead` leaving out an ended entry: pinned by "ARunWhoseEntryEndedDoesNotCount".
- A start in the same pass counting before the next task is weighed (`aheadRuns++`): pinned by "APlanAheadStartOfTheSamePassCounts…".
- A plan-ahead first pass in flight counting on a later tick (`flight.planAhead`, `planAheadRuns`): pinned by subtest "an earlier plan-ahead start still in flight…".
- `heldStart` branch posting the refusal of an admitted task: pinned by subtest "a start refusal of a task the check admits is posted…".
- Bound on a front task in `startReady` (`starts.go:176`, reached with `pastMaxRuns`): none.
- `BuildView`, admitted task shown ready: pinned by "ATaskThePlanAheadCheckAdmitsIsReady…" plus the `Ready()` invariant check.
- `BuildView` `AtPlanAheadMax` from listed runs: pinned by "RunsAheadOfTheirDependenciesAtMaxRuns…".
- `BuildView` bound-held task taking no slot, and `ahead++` for earlier plan-ahead starts in the view (`view.go:180-187`): none.
- `WaitingTask.Ready` honouring `PlanAhead` and `AtPlanAheadMax`: pinned by the `TestBuildView` invariant check.
- `dobbyTaskWait` lines: `TestDobbyLines` rows "ahead" and "queued". This is human-read output, so no test is owed.
- `planAheadReader.judge`/`planned` verdicts (recipe rows, Discussion, dependency kind, status, `ahead_of`, `run_settings` off): pinned by `TestDobbyTasks_PlanAhead` rows. `Pending` is asserted unchanged on every row.
- `planAheadReader.admits` on a failed read (hold the start, one Warn per episode): none.
- `DobbyRuns` setting `RunView.AheadMarked` from the board entry (`dobbyreads.go:342`): none.
- `LookupPlanAhead` order, default and refusal: pinned by the `TestLookupTaskSettings` plan_ahead subtest.
- `checkTaskSetting` plan_ahead branch and `LoadConfig`: pinned by `TestLoadConfig` rows for plan_ahead false and "no boolean".
- `shedbuild.HoldsRow`: pinned only through `TestDobbyTasks_PlanAhead` on the embedded recipes ("ADarnTaskIsHeld" and the true rows).
- `WritesDiscussion`: pinned by `TestWritesDiscussion` with one block level, and by the undiscussed and discussed tapestry rows in `TestDobbyTasks_PlanAhead`. No row nests one block inside another.
- `PlannedRows`: pinned by `TestPlannedRows` and by the Webster / Dependency-Await / Plan-* rows of `TestDobbyTasks_PlanAhead`.
- `loomrecipe.Expanded`: pinned through `TestDobbyTasks_PlanAhead`.
- `approve_seam` constants refactor in `shedrecipe` and `loomrecipe`: pinned by the existing Bouncer and `PastPlanApproval` tests (behaviour unchanged).
- The record's D6 tier1 criteria:
  - Stuck→Halted, guard-refused goto, goto to its own row, goto from blocked Dependency-Await to Plan-Write, `--resume-parked` reaching the merge, goto to Plan-Write judged Paused: pinned by the new `parkedrun_integration_test.go` tests and `TestParkedGoto_OverRealHub`'s `wantJudged`.
  - The refusals without the flag or with an undriven run: already pinned before this diff (`aheadawait_integration_test.go:915`, `pausehold_test.go:87`).

**Findings**

1. MEDIUM · design · `internal/battencli/dobbyreads.go:342`
   - Nothing tests that `DobbyRuns` reads `RunView.AheadMarked` from the run's board entry. The D8 bound on a run that no longer has a dependency pending but still carries `ahead_of` rests on this one line.
   - Deleting the line leaves every test green: `starts_test.go` sets `AheadMarked` by hand, and no `DobbyRuns` test mentions the field (grep over `internal/**/_test.go`).
   - Fix: add an `AheadMarked` assertion to the `DobbyRuns` reading test, a run whose entry carries `ahead_of` with no dependency pending.

2. LOW · design · `internal/battencli/dobbyreads.go:153-161` (`admits`)
   - Nothing tests that a judgment which fails to read holds the start (`PlanAhead` false) with a Warn episode.
   - Every hold row of `TestDobbyTasks_PlanAhead` would also pass if the judgment errored, so the table cannot tell a hold by verdict from a hold by failure.
   - Fix: add a row whose judgment fails, for example an unreadable board config or a malformed `run_settings` value, and assert `PlanAhead` false.

3. LOW · design · `internal/dobbyengine/starts.go:176`
   - No row covers a plan-ahead front task: an open front task is started past `beam.max_runs`, but the plan-ahead bound still applies to it.
   - The view's `isFront` branch (`view.go:176-177`) skips the bound, and no `TestBuildView` row pins either side.
   - Fix: add a front-task row to `TestStartReady_PlanAhead`, plus the matching `TestBuildView` row, with the counted runs at `beam.max_runs`.

4. LOW · design · `internal/dobbyengine/view.go:180-187`
   - The view's per-task `ahead++` (a plan-ahead start earlier in the queue counting toward the bound) and the rule that a bound-held task takes no slot are both unpinned.
   - Row "RunsAheadOfTheirDependenciesAtMaxRuns…" still passes with either broken: both listed runs carry NoSlot, so "plain" stays ready whether or not "ahead" took a slot. No row has two plan-ahead tasks.
   - Fix: add a `TestBuildView` row with two admitted tasks and one counted run at max 2 (second one `AtPlanAheadMax`), and a row where a bound-held task precedes a plain task with exactly one free slot.

5. NIT · design · `internal/shedbuild/planahead.go:110`
   - `WritesDiscussion` splits `BlockPath` on `/` to find an `undiscussed` gate on an outer block, but `TestWritesDiscussion` has no nested-block fixture, so the outer-block case is unpinned.
   - Fix: add a row where the discussion recipe sits in a block nested inside an undiscussed-gated block.

**Tool calls**
1. grep of `AheadMarked` and `plan_ahead` across `_test.go` files: to check whether any test outside the diff pins the new field and key.
2. grep for `refuseByAct` and `ReasonParked` in loomcli/battencli tests: to find whether the parked-start refusal without the flag was already pinned.
3. grep of parked tests in `ownercheck_test.go` and `integration_parkedresume_test.go`: same question, for loom start.
4. `sed` of `ownercheck_test.go` row names: to see whether it covers the parked refusal.
5. grep for `ResumeParkedFlag` and parked-refusal test rows: to confirm the earlier tests that pin the D6 refusals.
