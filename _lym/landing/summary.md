# Parallelize two slow smoke tests and shorten the force-kill wait

`TestSmokeStatusStrandAcrossDriverSeeds` and `TestSmokeTeardown` are slow tests.
`internal/loomcli`, which holds the first, sets the wall time of the whole `tier2` run.
This change runs the two tests' independent parts in parallel and takes the force-kill claim off the production reap timeout.
No after timings were measured, so no speedup figure is claimed.

## What changes

- The scenarios of `TestSmokeStatusStrandAcrossDriverSeeds` run in parallel, as does the test itself.
  Each scenario already had a hub and pair of its own.
  The steps within one scenario still run in order.
- Each step of `TestSmokeTeardown` now copies a hub of its own, with that hub's own tmux server, and runs in parallel.
  A failing step no longer stops the steps after it.
- The `DownForceKillsSighupImmunePaneChildren` step moves from `reedcli` to `reedengine`,
  as `TestDown_ForceKillsHangupImmunePaneChildren`.
  It calls `Engine.Down` directly with a 3 s reap timeout.
- The engine's teardowns read their reap timeout from a new unexported field, `Engine.reapTimeout`.
  `NewOver` sets it to `reapExitTimeout` (15 s), so production behaviour is unchanged.

## Design notes

- The field exists so the force-kill test does not wait out the production timeout.
  `ReapSession` does not read the field: its reap takes its own `timeout` argument, where zero selects `reapExitTimeout`.
- The test payload forks its late child from its SIGHUP handler instead of after a fixed `sleep 5`.
  The child therefore starts after `Down` has taken its snapshot, whatever the machine's load.
- The test asserts that no late child exists before `Down`.
  After `Down`, the hangup-immune shell, every pid in the engine's pane subtree snapshot and the late child must be gone.
- The new test file is excluded from Windows builds, because the payload needs a shell-level SIGHUP trap.

## To check by hand

- `internal/reedengine/downforcekill_integration_test.go`: the pids checked after `Down` come from
  `paneProcessTreePIDsLocked`, the same snapshot code `Down` uses.
  A snapshot that missed the immune shell would miss it in both places.
  The test now also checks the pid the shell records itself; confirm that this independent check is enough.
- The same file: confirm that the check that no late child has forked before `Down`,
  carried over from the removed `reedcli` step, is present and sufficient.
- Time `TestSmokeStatusStrandAcrossDriverSeeds` and `TestSmokeTeardown` to see what the change saves.
- Both tests now start more tmux servers or sessions at once; watch for flakiness on a loaded machine.

## Merge danger

**Door:** two-way
**Blast radius:** reed
