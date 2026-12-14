# Tented creel smoke tests time out under gate load

`creel-smoke-load-timeouts` · Task · bug, creel, shuttle · starting · Worktree-Create

Depends on: [`tent-mail-to-own-orch`](design-tent-mail-to-own-orch.md)

## Seen

On Neve, two landing gates whose branches change no creel, broker, shim, tenting or shuttle code failed on `internal/creelcli` smoke subtests:

- dobby-recurring-tasks (head ba68af938):
  `TestSmokeTentedGitReachesTheHostThroughTheShim/AFailingPreCommitHookStopsTheCommit` and `.../APreCommitHooksStageLandsInTheCommit`,
  the daemon socket giving no answer within its 5 s wait;
  and `TestSmokeTentedMergeTaskRunsItsStepsOnTheHost/AMergeNeverMovesTheBranchHeadNames`,
  shuttle: the join cap passed before the run recorded its result.
- farm-tier1-cmd-lym-oom: `TestSmokeTentedGitReachesTheHostThroughTheShim/TheShimsFigures` (one of 20 timed commits),
  and on a re-run alone through the gate `.../APreCommitHooksStageLandsInTheCommit`;
  the daemon log showed the stage served but no commit within 5 s.

Run alone through tier 2, the shim test once passed with its first failing subtest at 4.35 s against the 5 s wait.
The 5 s is `brokerKeepWarmCap` in `internal/creelcli/smoke_broker_test.go`,
and it also bounds each broker answer, since creelengine's `Broker` sets the connection deadline to its retry cap.
These tests run on the local machine because the farm skips them (no Landlock), alongside the rest of tier 2.

## Design

First trace whether the failure is a slow host-side commit under load or a stall in the daemon's broker-git path.
A stall is fixed in the daemon.
A slow commit gets a test margin that holds under a loaded tier-2 run, or a wait on a readiness signal instead of a fixed time,
without slowing the broker tests that wait out the cap.
