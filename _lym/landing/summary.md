# dobby: start a task ahead of dependencies whose plans are approved

The dobby can now start a released task while its dependencies are still pending, as soon as each dependency's plan is approved.
The run then plans against the dependencies' snapshots and parks at its `Dependency-Await` row until they land.
Before this change, a pending dependency always held the start, so a chain of tasks planned one link at a time.

## What changes

- **The plan-ahead start.** A released task with pending dependencies starts when all of these hold:
  - its recipe's rows hold a `Dependency-Await` row, and its run needs no Discussion:
    the recipe has no Discussion approval row the run would reach, so jacquard does and tapestry does on a discussed entry;
  - `beam.plan_ahead` is on for the task;
  - each pending dependency counts as planned.
- **Counts as planned.** A dependency counts as planned when it is a task entry with no `ahead_of` mark,
  its recipe's rows hold a `Plan-Write` row, and its run status names a row on its recipe's main line
  from the `on_done` of the row carrying `approve_seam: plan` onward.
  - The recipe is read through its block rows, so a tapestry dependency at `running · Webster` counts through its Jacquard block.
  - The main line follows `on_done` alone, so `Plan-Bouncer`, `Plan-Burler-Review` and `Plan-Burler-Fix` do not count.
  - A dependency that itself started ahead (it carries `ahead_of`) holds the task, so a chain has one parked run at a time.
    The next link may start once that run's `Dependency-Await` has merged and cleared its mark.
- **The bound.** No plan-ahead start goes while the dobby's plan-ahead runs number `beam.max_runs` or more.
  These are the listed runs whose entry, not ended, carries `ahead_of` or has a dependency pending,
  plus plan-ahead first passes that have not written a status yet.
  Each start counts before the next task is weighed.
  A held plan-ahead start does not stop a later plain task from starting.
- **`beam.plan_ahead`**, a new per-task beam setting, `true` by default.
  The dobby reads it before the task has a worktree, so `dobbyengine.LookupPlanAhead` reads the entry's `run_settings` first,
  then the usual chain of worktrees up to the prime, then the template.
  `LoadConfig`, `CheckLocalValues` and the per-task lookup refuse a value that is not a YAML boolean.
- `boardengine.Dependencies.Pending` is unchanged: a plan-ahead task still lists its dependencies as pending.
- **The view.** `lym beam status` and the beam window show such a task as `ready to start ahead of dependencies <slugs>`,
  or `waits on runs ahead of their dependencies at beam.max_runs <n>` while the bound holds it.
  `WaitingTask` gains `plan_ahead` and `at_plan_ahead_max`.
- A start refusal awaiting the slug of a task the plan-ahead rule admits is posted, as it is for any task nothing else holds.

## Design decisions

- The rule reads the recipe's rows, never its name.
  `shedbuild.Recipe` gains `HoldsRow`, `WritesDiscussion` and `PlannedRows`, which work on an expanded recipe,
  and `loomrecipe.Expanded` hands the expanded embedded recipe to a reader.
  `WritesDiscussion` tells the Discussion by its `approve_seam: discussion` row,
  passed over for a discussed entry when it sits in a block gated `undiscussed`.
- `approve_seam` and its two values are now named constants in `shedrecipe`,
  used by the Bouncer constructor, `loomrecipe.PastPlanApproval` and the new reader.
- The judgment of a released task runs in `battencli.DobbyTasks`, which already reads the board for the dobby and its view.
  It sets the new `TaskView.PlanAhead`.
  The dobby's start step treats a pending dependency as no hold when `PlanAhead` is set and applies the bound itself.
  A judgment that fails to read, such as an unreadable board config or setting, holds the start and logs one Warn per episode.
- `RunView` gains `AheadMarked`, read from the run's board entry, which the bound counts beside `DependencyPending`.
- The dependency's status is read as its latest transition.
  A dependency sent back past its plan approval after the task started does not stop the task;
  `Dependency-Await` merges whatever lands.

## Test coverage

- `TestDobbyTasks_PlanAhead` (`internal/battencli`, tier0) drives the reader over a real hub board and the embedded recipes.
  It covers jacquard and discussed tapestry tasks starting ahead of a dependency at Webster or Dependency-Await,
  and a hold for a darn dependency, a project, a note, a dependency at Plan-Write, Plan-Bouncer,
  Plan-Burler-Review or Plan-Burler-Fix, one with no run status, one carrying `ahead_of`,
  `beam.plan_ahead` off in the task's `run_settings`, an undiscussed tapestry task and a darn task.
  Every case also asserts that Pending still lists the dependency.
- `TestStartReady_PlanAhead` (`internal/dobbyengine`, tier0) covers the start step:
  a start ahead of a pending dependency, the bound from runs with `ahead_of` (parked or taking a slot),
  an ended entry not counting, starts in the same pass counting, an earlier start still in flight counting,
  and the refusal notice.
- `TestBuildView` rows show an admitted task ready and a bound-held one held, and `TestDobbyLines` renders both.
- `TestLookupTaskSettings` and `TestLoadConfig` cover `beam.plan_ahead`'s lookup order, default and refusals.
- `TestWritesDiscussion` and `TestPlannedRows` (`internal/shedbuild`) cover the recipe readings on fixture recipes,
  including the `on_stuck` ring left off the main line and a block carrying the line on to its exit.
- New tier1 tests in `internal/loomcli/parkedrun_integration_test.go` cover parked-run paths that no earlier test reached:
  - a `Dependency-Await` Stuck on a refused merge clears the park mark, reads as Halted, and merges once the cause is fixed;
  - a goto the recipe's guard refuses leaves the run Parked with its mark;
  - after a goto of a parked run to its own row, the next call parks again or merges;
  - a goto from a blocked `Dependency-Await` to `Plan-Write` settles the record, so the next `Dependency-Await` merges nothing;
  - a run parked at `Ahead-Await` or `Dependency-Await` with nothing pending reaches the merge under `--resume-parked`.
  - `TestParkedGoto_OverRealHub` now also checks that a goto to `Plan-Write` leaves the run judged Paused.
- A dobby start, which a hub start, a beam start and a hibernate wake each cause, giving a parked run no pass is pinned by `TestParkedRuns`.

## To check by hand

- Run a chain on a live hub: A (jacquard) through its plan approval, B depending on A,
  and check that the dobby starts B, B parks at `Dependency-Await`, and B merges once A lands.
  No test runs a dobby end to end over two real runs.
- The `--resume-parked` test does not run `lym loom start` whole.
  That path needs reed, tmux and a driver spawn, so the test runs the start's two admission checks and then calls the row.
  At `Dependency-Await` the call goes on into the plan re-align, which the fixture has no plan for,
  so that case asserts the merge marks only.
- `TaskView.Fingerprint` is the hash of the task's own entry, so a refused plan-ahead start keeps its backoff
  when only the dependency's status changes.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
