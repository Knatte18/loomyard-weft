# landingshed tests: cut the gate, fixer, batch and lock tests to risks

The tests of Finalize's gate, merge fixer, landing batch, landing queue and parent lock shrink by a quarter of the package's test lines.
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
| test lines | 15174 | 11403 |
| top-level `Test` functions, `TestMain` included | 120 | 88 |
| git processes started by the package's integration tests | 819 | 819 |

## What is removed with nothing in its place

- how long a batch leader waits for other runs, and the row medians behind it: `finalize_gather_test.go`;
- the literals of the fixer's and the ahead-align session's seat tables: `TestFixerTable`, `TestAheadAlignTable`;
- the texts about flaky gate failures in a landing's message and pull request body;
- the hand-off and move-mark record tables, and how often a chain is built again;
- the halt of a paused lock wait, and the lock wait's marks, reasons and logs;
- which session a fixer's halt names, and the copy of its report that is kept.

## What moved or was merged

- `TestVerifyGate_PassesOnlyATreeTheVerifyPassed` is one table of verify results.
  It replaces eight `TestVerifyGate_` tests, and it covers the runner crash that had a Finalize test of its own.
- `TestFinalize_NarrowsTheGateToTheDiff` takes the beam and unreadable-change rows of `TestFinalize_ChangeTrustsNarrowing`.
- `TestFinalizeVerify_DirtyTreeHalts` takes the case of the merge that is made again.
- `TestFinalize_LockRecheckAndLanding` now also checks that a landing that ends in an error frees the lock,
  and `guardedrows_test.go` is gone.
- `TestLeadBatch_GatesTheChainAndActsOnItsVerdict` gains a probe that fails on another test,
  and the separate test of the probe is gone.
- `TestFinalize_StaysOutOfBatchesWhileItWaitsBehindQueuedRuns` replaces the test of a run that waits to land alone.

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

A wrong push: the pushed and deleted remote rows of `TestFixerRun_Outcomes`.

A record written wrong: `TestFinalizeVerify_FailureRecord`, `TestFixerAttempts` and `TestRunAheadAlign`,
each with fewer cases.

Exempt as cheap tables or parsers: `TestGateHaltKind`, `TestHandsBack`, `TestComputeOverlap`, `TestParseFixerReport`,
`TestParseFixReviewReport`, `TestParseRealignReport` and `TestCheckRealignReport`.

The research docs under `docs/research` record the cut and the stand-ins that remain.

## To check by hand

- `runQueueUpkeep` in `finalize_queue.go`: the backstop must run before the prune,
  or a dead run's entry can be dropped before it gets its landed outcome.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
