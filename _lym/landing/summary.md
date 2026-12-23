# landingshed tests: cut the gate, fixer, batch and lock tests to risks

The tests of Finalize's gate, merge fixer, landing batch, landing queue and parent lock shrink,
taking about a quarter of the package's test lines with them.
A narrow test or row stays only when it alone guards against lost work, an ungated landing, a wrong push,
removal of a pair in use, or a record or run state written wrong.
Cheap rule tables, report parsers and repository guards are exempt and stay.

Changes to wording, call order, log lines, wait marks, session naming or batch wait timing can now pass the tests unseen.

One piece of production code changes, with the same behavior:
`runQueueUpkeep` in `finalize_queue.go` calls the queue's backstop and then its prune, in a row.
The step type and the function that listed the order are gone, and a comment there keeps the reason for the order.
No test pins that order any more.

## Figures for `internal/landingshed`

| | before | after |
|---|---|---|
| production lines | 13708 | 13688 |
| test lines | 15174 | 11554 |
| top-level `Test` functions, `TestMain` included | 120 | 88 |
| git processes started by the package's integration tests | 819 | 819 |

## What is removed with nothing in its place

- how long a batch leader waits for other runs, and the row medians behind it: `finalize_gather_test.go`;
- the literals of the fixer's and the ahead-align session's seat tables: `TestFixerTable`, `TestAheadAlignTable`;
- the texts about flaky gate failures in a landing's message and pull request body;
- the hand-off and move-mark record tables, and how often a chain is built again;
- the lock wait's marks, reasons and logs;
- which session a fixer's halt names;
- in a fixer run: a dirty tree with a turn left, a turn past `landing.fixer_timeout_min`, an unparseable report,
  a gate over its time budget after a turn, the moves of the remote tip that are no push, a failed read of the task head,
  a start that ends on the setup screen or in another error,
  and a kept report's number after a turn is given back or the attempt record is removed;
- through `Finalize`: a failure the moved parent has fixed, a parent that moves during every gate,
  an operator's acceptance moving the baseline at a later merge,
  and a fixer in the retry after a merge-in-required error;
- the parent lock being free during a fixer and a fix review session,
  a spent entry resumed over a passing gate,
  and the queue place and attempt count of a resume or a re-entry from another row;
- before the lock: a failure fixed during the pre-verify, a parent that moved during its gate,
  and a run that the lock holder's young gate can still take, which does not pre-verify;
- through `Finalize`: the halt with no fixer when the first gate's test runner crashes;
- which runs free the lock to wait behind queued runs: a landing that merges or drops a pull request,
  a fixer change the pre-verify judged, a run that waited before, work the parent already holds,
  and a queued run that lands alone too;
- how else that wait ends: a run that joins meanwhile, a pause, and the lock staying free too long;
- how many turns an ahead-align session gets over a spent, partly spent or other row's attempt record;
- the failure record of a trace that fails or of an empty head.

## What moved or was merged

- `TestVerifyGate_PassesOnlyATreeTheVerifyPassed` is one table of verify results.
  It replaces the narrow `TestVerifyGate_` tests.
  Of the runner crash that had a Finalize test of its own, it covers the gate's verdict only.
- `TestFinalize_NarrowsTheGateToTheDiff` takes the beam and unreadable-change rows of `TestFinalize_ChangeTrustsNarrowing`.
- `TestFinalizeVerify_DirtyTreeHalts` takes the case of the merge that is made again.
- `TestFinalize_LockRecheckAndLanding` now also checks that a landing that ends in an error frees the lock,
  and `guardedrows_test.go` is gone.
- `TestLeadBatch_GatesTheChainAndActsOnItsVerdict` gains a probe that fails on another test,
  and the separate test of the probe is gone.
- `TestFinalize_StaysOutOfBatchesWhileItWaitsBehindQueuedRuns` replaces the test of a run that waits to land alone,
  and drives one case: a run with an unjudged fixer change waits until the queued run lands.

## What stays, and the risk it guards

An ungated or unreviewed landing:

- `TestFinalize_GateAndFixer`, `TestFixerRun_Outcomes`, `TestFixCap_Exceeded` and `TestAcceptFixReview`;
- `TestFinalize_NarrowsTheGateToTheDiff`, `TestVerifyGate_PassesOnlyATreeTheVerifyPassed`,
  `TestVerifyGate_RealVerifytreeScenario` and `TestFailedTestsProbe_RunsOnlyNamedGoTests`;
- `TestFinalizeVerify_DirtyTreeHalts`, `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock`,
  `TestFinalize_MergesWithNoLockAndGatesUnderTheLock` and `TestFinalize_LockRecheckAndLanding`;
- `TestParentGuard_EnsureTakesFreeLockAndWaitsBehindAnother`
  and `TestFinalize_StaysOutOfBatchesWhileItWaitsBehindQueuedRuns`;
- the batch tables in `finalize_batch_test.go`, `finalize_queue_test.go`, `finalize_queue_rules_test.go`
  and `finalize_join_test.go`, some of which also guard lost work.
  `TestStepAfterBisection_PicksWhatLeadBatchDoesNext` is among them,
  since a leader whose lock was freed must not go on to land.

A wrong push:

- the pushed and deleted remote rows of `TestFixerRun_Outcomes`;
- `TestFinalize_LockFreePassMergesTheUpstreamTipOfAnAheadParent` and `TestFinalize_LockFreePassStops`:
  a parent ahead of its upstream by more than owed landing tips, a run origin has ended,
  and a failed read of owed landings or of the parent's push state
  stop the landing before any merge into the parent.

A record written wrong: `TestFinalizeVerify_FailureRecord`, `TestFixerAttempts` and `TestRunAheadAlign`,
each with fewer cases.

Exempt as cheap tables or parsers: `TestGateHaltKind`, `TestHandsBack`, `TestComputeOverlap`, `TestParseFixerReport`,
`TestParseFixReviewReport`, `TestParseRealignReport` and `TestCheckRealignReport`.

The research docs under `docs/research` record the cut and the stand-ins that remain.

## To check by hand

- `runQueueUpkeep` in `finalize_queue.go`: the backstop must run before the prune,
  or a dead run's entry can be dropped before it gets its landed outcome.
- `finalize_recheck_test.go`, `TestFinalize_LockRecheckAndLanding`:
  the errored-landing subtest must fail only after the parent lock is taken,
  or it passes even when an errored landing keeps the lock.
- The same test: the paused-wait subtest must drive the halt of a paused parent lock wait through `Finalize`,
  spending the pause.
- `finalize_gate_test.go`, `TestFinalize_GateAndFixer`:
  an escalate halt with `Deps.EscalateJudgedFirst` set must carry `EscalateStopPrefix`.
- The fixer attempt record: an escalate takes its turn back, a session that fails to start takes its charge back,
  and a fixed end clears the pending fix review.
  See `TestFinalize_GateAndFixer` and `TestRunAheadAlign`.
- `TestFinalize_GateAndFixer`: the kept copies of the fixer and fix review reports are checked
  on the halt for spent fix review rounds, not on a landing.
- `finalize_preverify_test.go`, `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock`:
  a run that another run's batch lands during its pre-verify must run no fixer.
- `verifygate_test.go`, `TestVerifyGate_PassesOnlyATreeTheVerifyPassed`:
  a failed verify that writes no failure record, such as a timeout, must remove the record an earlier failure left.
- The `Loosened-Check` trailers and the list of removals above: compare them against the deleted rows.
- The same trailers give their reasons in words, with no measured cause:
  the removals follow from the rule about risks above.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
