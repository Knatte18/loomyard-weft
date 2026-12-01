# dobby: start a task ahead of dependencies whose plans are approved

Dobby held every released task until its dependencies were done, so a chain of dependent tasks planned and built one link at a time.
It now starts a task while a dependency is still unlanded, once that dependency's plan is approved.
The new task either parks before planning or plans first and then parks, and builds only after the dependency has landed.
This turns on the plan-ahead path end to end, and it is on by default.

## What changes

- **The plan-ahead start.** A released task starts ahead of its pending dependencies when all of these hold:
  - its recipe's rows hold a `Dependency-Await` row, and its run writes no Discussion (jacquard, or tapestry on a discussed entry);
  - `beam.plan_ahead` is on for it;
  - every pending dependency counts as planned.
- **Counts as planned.** The dependency is a task entry with no `ahead_of` mark, and its recipe holds a `Plan-Write` row.
  Its run status also names a row on the `on_done` line that follows the plan's approval row.
- **`beam.plan_ahead`.** A new per-task beam setting, boolean, default `true`.
- **The bound.** No plan-ahead start goes while the plan-ahead runs number `beam.max_runs` or more.
  These are the listed runs that carry a mark or have a pending dependency, plus plan-ahead first passes with no run yet.
  A run whose board entry is done or gone, or that is recorded as owned elsewhere, does not count.
- **Views.** `lym beam status` and the overview show such a task as ready, naming the dependencies it starts ahead of,
  or as waiting on the plan-ahead bound.
  A refused start of such a task is posted like any other.

## Design decisions

- `boardengine.Dependencies.Pending` is unchanged: it stays the build condition.
  Plan-ahead is a second readiness check beside it.
- The rows decide, never the recipe's name.
  `shedbuild.Recipe` gains `HoldsRow`, `WritesDiscussion` and `PlannedRows`, read over expanded block rows.
  `PlannedRows` follows `on_done` only, so a dependency in the plan's review ring does not count.
- One parked run per chain: a dependency that itself started ahead holds its dependents until its mark clears.
- The run state of the status is not read, only its row, so a halted dependency past plan approval counts.
- The dependency's status is its latest transition.
  A dependency sent back past plan approval after the new task has passed `Ahead-Check` does not stop that task;
  the later re-align meets whatever lands.
- `beam.plan_ahead` is read before the task has a worktree, so the entry's `run_settings` is read first.
  `PATTERN-config-layers` records this.
- A plan-ahead judgment that cannot be read admits nothing and logs one warning per failure episode.
- The plan-ahead bound holds an open front task too, although that task starts past `beam.max_runs` otherwise.

Also in the diff: `TestStartScriptInstallsAndStartsTheServer` in `internal/gatecli` now picks another port when the bind fails.

## To check by hand

- Confirm that the view and the start step agree on an open front task at the plan-ahead bound.
  `BuildView` (`internal/dobbyengine/view.go`) and `startReady` (`internal/dobbyengine/starts.go`) both hold it,
  and `TestBuildView` and `TestStartReady_PlanAhead` each have a case for it.
- Confirm the coverage of `RunView.AheadMarked` at its one writer, `DobbyRuns` (`internal/battencli/dobbyreads.go`).
  A `DobbyRuns` test in `internal/beamcli/dobbypairanchor_test.go` asserts it for marked and unmarked entries.
- No test runs a plan-ahead chain with live agents.
  The integration test of a parked run's resume pass calls the await row in process after the start's checks,
  and does not drive the steps that spawn a driver.
- How often plan-ahead pays off depends on the check session's verdicts, and no figure for that exists yet.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
