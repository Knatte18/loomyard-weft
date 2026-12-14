# Widen the keep-warm cap of the tented git and merge smoke tests

The tented smoke tests in `internal/creelcli` failed when the machine was busy, on branches that change no creel, broker, shim or shuttle code:
`TestSmokeTentedGitReachesTheHostThroughTheShim` (its pre-commit hook subtests and `TheShimsFigures`) and
`TestSmokeTentedMergeTaskRunsItsStepsOnTheHost/AMergeNeverMovesTheBranchHeadNames`.

## Cause

The broker path is slow under load, not stalled.
On an idle machine a brokered commit takes about 200 ms (median of 20, recorded in `internal/gitshim`'s package doc).
The failures hit three separate daemon paths: a stage, a commit, and the join on a gated merge run.
In each case the daemon log shows the earlier operations served.

All three test files share one keep-warm cap of 5 s, `brokerKeepWarmCap`.
That cap is more than the retry limit:
`creelengine.Client.Broker` sets each connection's deadline to the cap, and a gated run's join waits at most the cap.
Host work that a loaded run slows past 5 s therefore fails the tented call, even though the daemon serves it.

## Change

- `brokerLoadedCap` (30 s) is a new cap.
  The new helper `loadedCapFor` sets it through `claude.keep_warm_cap_roles` for the roles whose calls must end on the host's answer:
  the writer role (`brokerWriterRole`) in both tests, and Master's role in the merge test.
- The broker test's caller role keeps the 5 s cap.
  That test waits the cap out several times on purpose (no daemon, a run past its cap, a join past its cap), so it runs no slower.
- `brokerCallWindow` is now derived from the wider cap (45 s becomes 120 s).
  A tented call that chains brokered operations, such as a hook's stage followed by the commit, therefore ends on its own status.
  The window costs time only when a test fails.

## Design decisions

- No test reproduces the load.
  The failures show only under a loaded run of the slow test tier, and no test reproduces that load deterministically.
  The changed tests pass on an idle machine both before and after the change.
- The margin is a per-role cap rather than a wait on a readiness signal.
  The cap is the limit the production client applies to each broker answer, so the test keeps exercising that limit,
  only with a margin that fits a loaded machine.

## Merge danger

**Door:** two-way
**Blast radius:** tests
