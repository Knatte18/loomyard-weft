# Run watch tells no landing; beam.land_notice is the one landing mail

The run watch mailed the orch a `[run watch] <slug>: landed` line for every landing under `beam.run_watch: stops`, the default, and under `rows`.
That made `beam.land_notice` redundant: the orch heard of every landing whether or not the task asked for the notice.
Now `beam.land_notice` is the one setting for landing mail, set `on` in the prime's `beam.yaml` so every task gets it, and a task may still turn it off.

## What changes

- `watchRun` in `internal/dobbyengine/runwatch.go` owes no line for a reading whose derived state is `landed`, at any level.
  The memory still keeps the reading, so later ticks compare against it as before.
- `watchStop` no longer lists `runfsm.Landed` among the stop states.
- `RunWatchState` drops `LandNotice` and `AheadOfLand`, and `watchRun` drops its landing-notice argument.
  They only existed to skip the landed line when the landing notice was on.
  A state record an older binary wrote still loads, since the decoder ignores the two keys.
- `beam.land_notice`'s help in `template.yaml` says it is the one landing mail and that `on` in the prime's `beam.yaml` reaches every task, which a task may turn off.
  A new `TestLookupTaskSettings` row pins that the prime's `on` reaches a task that sets nothing nearer.
- The orch role's notices section drops the `landed` run-watch line, and its After landing section says only the landing notice reports a landing, set at the prime and not per task.
  The board skill's line on asking for the notice per task now says how a task turns it off.
- The dobbyengine package doc and the overview doc are updated to match.

## Design decisions

- A landed reading is suppressed at every level, `rows` included, not only removed from the `stops` set.
  A landed reading always has batten `done`, which `watchStop` already counts as a stop, so dropping `Landed` from the switch alone would still send the line.
  A failed Land or Worktree-Teardown row leaves batten blocked, so its derived state is not `landed` and its stop line still goes.
- The template default stays `off`.
  Turning landing mail on for the hub is a value in the prime's `beam.yaml`, not a change to the shipped default.

## Tests

- `TestRunWatch`: a normal landing under `stops` posts no line;
  a landing under `rows` posts its row lines but no landed line;
  the level kept from ahead of Land is now pinned through a blocked Worktree-Teardown past Land, which is the stop it still governs.
  The rows that pinned the copied landing-notice reading are gone with it.

## Merge danger

**Door:** two-way
**Blast radius:** dobby

A hub whose prime's `beam.yaml` does not set `beam.land_notice: on` stops hearing of landings once this lands.
