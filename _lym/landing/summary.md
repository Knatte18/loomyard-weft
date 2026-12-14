# creelcli: widen the keep-warm cap in tented git and merge smoke tests

`TestSmokeTentedGitReachesTheHostThroughTheShim` and `TestSmokeTentedMergeTaskRunsItsStepsOnTheHost` failed under loaded test runs.
Both ran the roles that reach the host under the 5 s keep-warm cap,
which also bounds each broker answer and a gated run's join.
The failures are read as slow host work, not a stalled daemon:
the daemon log showed the ops served, the failures fell on separate daemon paths,
and a brokered commit has a median of 201 ms on an idle machine.
The change is to test code only.

- The `darn` role in both tests, and the Master role (`webster`) in the merge test,
  now get a 30 s cap (`brokerLoadedCap`) through `keep_warm_cap_roles`.
- The default tented cap stays 5 s, so the caller in `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker`
  keeps it and that test still waits out the cap quickly.
- `brokerCallWindow`, shared by these tests, is now derived from the 30 s cap and goes from 45 s to 120 s.
  A call that never ends therefore takes longer to fail.

30 s is a chosen margin over the 5 s that was passed, not a measured bound.
No test reproduces the load.

## To check

- The tests have not been shown to hold under a loaded test run, which is the only condition the failures appeared in.
- `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` still makes its host calls under the 5 s cap,
  so it remains exposed to the same slowness.
- The `brokerKeepWarmCap` comment in `internal/creelcli/smoke_broker_test.go`
  was stale in calling it the cap of every tented call.
  Confirm that its new wording, the default cap, matches the roles that override it.
- The `Loosened-Check` trailer for the wider call window first named only the caller test and gave no measured cause.
  Later commits on the branch restate it for all three tests; confirm those trailers, since the first one remains in history.
  They give 201 ms as the median of a stage and commit, but it was measured for the commit alone.

## Merge danger

**Door:** two-way
**Blast radius:** creelcli
