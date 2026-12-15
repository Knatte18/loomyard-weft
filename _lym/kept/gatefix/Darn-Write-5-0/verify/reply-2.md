## Fixed

- `internal/shuttleengine` `TestRunner_StartsSessionsInTenter/InAHubReadsBoltsConfigWithThisMachinesPathsAndProbesTheGuardedPaths`:
  the expected guarded paths lacked the records store's `objects`, `refs` and `logs`, which the guard now probes.
  I added the three paths to the expected list in `internal/shuttleengine/tenter_test.go`; no assertion is weakened.

## Left

- `internal/cardverify` `TestRunner/a_raw_line_runs_inside_the_tenter_Confine_returns,_and_a_Confine_error_fails_it_unrun` (`exited 126`):
  it passed on rerun with no change, so it looks environmental or flaky.
  I changed nothing for it.

## Result

`lym gate test --gate darn-write` ran clean: 0 failed. It skipped 2 tests that need `cargo` or `node` on this machine.
The worktree is clean.
