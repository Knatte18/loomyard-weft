## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-14): No test seam: the smoke-test timeouts show only under a loaded tier-2 run

Decision: The fix raises the writer and Master roles' keep-warm cap to 30 s in the git-shim and merge smoke tests, keeps the broker caller's 5 s cap, and adds no test that reproduces the load.

Rationale: The trace shows the brokered git path slow under load, not stalled: idle commits take about 200 ms, failures fell on three separate daemon paths and the daemon log shows each op served. The failures appear only under a loaded tier-2 run, which no test reproduces deterministically, and the changed tests pass on an idle machine.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - call-window-loosened-check-trailer (class consistency, severity MEDIUM, open in rounds 1)
  - keep-warm-cap-comment-stale (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
