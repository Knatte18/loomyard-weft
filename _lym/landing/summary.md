# Stop the two slowest tmux smoke tests from waiting in series

`TestSmokeStatusStrandAcrossDriverSeeds` (`internal/loomcli`) and `TestSmokeTeardown` (`internal/reedcli`) ran their independent scenarios one after another.
One teardown step also waited out reed's 15 s production reap timeout.

## What changes

- **reed's reap timeout is an engine field.**
  `reedengine.Engine` gains `reapTimeout`, which `New` sets to `reapExitTimeout` (15 s, unchanged).
  Every engine teardown that reaps pane children or the server reads the field instead of the constant:
  `Down`, the server-gone wait, the socket reap, `RemoveStrand`, `ReplaceStrand`, `EndStrandProcess` and the dead-name reclaim.
  Production behaviour is unchanged.
- **The force-kill check moves into reedengine.**
  The `DownForceKillsSighupImmunePaneChildren` step of `TestSmokeTeardown` checked that `reed down` force-kills a pane child that survives the hangup.
  Driven through the CLI, it could only wait out the full 15 s before the force-kill.
  It is now `TestDown_ForceKillsHangupImmunePaneChildren` in `internal/reedengine/downforcekill_integration_test.go`,
  which builds the engine directly and gives `Down` a 3 s reap timeout.
  The assertions are the same: every snapshotted pane descendant and the late session member are gone when `Down` returns.
  The payload used to fork its late child after a fixed `sleep 5`.
  It now forks it in its SIGHUP handler, which runs only after `Down` has taken its snapshot,
  so the late child no longer depends on a sleep fitting inside the reap window.
  One run of the new test passed in 3.5 s, which is the 3 s window and the force-kill: the immune child survived the hangup.
- **`TestSmokeTeardown`'s remaining steps run in parallel.**
  Each step now copies its own hub, so it has its own tmux server, and calls `t.Parallel`.
  The steps used to share one hub and ran in series, chained on each other's success.
  The steps, their cycles and their assertions are otherwise unchanged.
- **`TestSmokeStatusStrandAcrossDriverSeeds` runs its scenarios in parallel.**
  Its four scenarios already each built their own hub and pair.
  The test and each scenario now call `t.Parallel`; the steps inside one pair still run in order, since they share its reed session.
  `TestRecordSeedStuck_ResumeRunsDiscussion` already runs these same fixtures in parallel subtests.

## Design decisions

- The reap timeout is an unexported field rather than a config key, since only a test needs another value.
  A test reaches it from inside `reedengine`, so the force-kill check moved there rather than to a new reed setting.
- `assertSiblingStaysLive`'s 2 s window in the sibling-worktree step stays.
  It checks that nothing happens to the sibling, so it has no event to wait on.

## Merge danger

**Door:** two-way
**Blast radius:** reed
