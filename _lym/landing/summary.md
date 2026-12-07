# loomcli tests: skip push backoff and lock poll waits, split flows

The live-hub tests of `internal/loomcli` (`tiergate` level 1) were measured at 25 to 29 s against a target of 15 s,
see `docs/research/speed/test-speed-remeasure-2026-12-07/report.md`.
A few serial flow tests held much of that time.
In a diagnostic run on the base, `TestParentPush_PlainRunsOnThePrime` took 24.6 s,
and 14.6 s of it was two scenarios sleeping out a real push backoff.
This change removes the waits the flows sat through and splits the longest queued-Finalize flows.
The measurements below do not show a cut in the package's total time, and no run after the change meets 15 s.

## What changes

- **The done write's board push backs off on a told sleep.**
  The parent step's done write opened the hub's board with the real push backoff of about seven seconds.
  `runpusher.BoardDoneWrite(hubPath, backoffSleep)` now builds the done write.
  Production passes nil, which keeps the real backoff.
  The parent-push fixture passes a sleep that returns at once, only after its board origin starts refusing pushes.
  The new `boardengine.HubConfig` loads the config it opens the board from, and `boardengine.OpenHub` uses it too.
- **The parent lock wait polls on a told timer.**
  A Finalize run waiting for the parent lock polls from a one-second floor.
  `landingshed.ParentLockDeps.Sleep` now feeds the guard's wait, and production leaves it nil, a real timer.
  The queue fixture passes a ten-millisecond timer.
  It is a real timer rather than a no-op, so the wait does not spin.
  `TestWire_EverySeamFilled` lists `Landing.Lock.Sleep` as nil by design.
- **The five longest queued-Finalize flows run as two flows each**, each flow over a hub of its own, side by side:
  `TestFinalizeQueue_SingleRunFlow` and `TestFinalizeQueue_SingleRunLockAndBackstop`;
  `TestFinalizeQueue_LandsABatch` and `TestFinalizeQueue_BatchLeavesOutRuns`;
  `TestFinalizeQueue_BatchMeetsAMovingParent` and `TestFinalizeQueue_BatchGivenUpForItsLeader`;
  `TestFinalizeQueue_BisectsAFailedBatch` and `TestFinalizeQueue_BisectionStops`;
  `TestFinalize_IndexRowOverRealParents` and `TestFinalize_IndexRowOfHandLandings`.
  No phase changes what it asserts.
  The spent-fixer bisection phase now adds its own waiting run, which an earlier phase on the same hub used to leave behind.

## Design decisions

- No further decision code moves into I/O-free rows, and the split flows do not share one hub.
  `7a25dac71` already moved the queued-Finalize and parent-push decisions into such rows,
  and what was left was waits and serial chains.
- A split costs one more hub copy.
  The split flows spent 0.09 to 0.62 s outside their subtests, hub copy included.
  Each flow still shares one hub across its phases.

## Measurements

Each run was the level-1 tests of `./internal/loomcli` alone, with `-count=1 -v`.
Base is `239b08d26`, from a separate checkout.
After is `dd3b091c1`; the one later commit changes only when the parent-push fixture swaps in its no-op sleep.
The runs went back to back in the order base, after, after, base.
Load is the 1-minute load average just before each run, and Test is the time on go's `ok` line.

| Run | Side | Load | Test (s) | Slowest top-level test (s) |
|---|---|---|---|---|
| 1 | base | 28.8 | 41.1 | `TestParentPush_PlainRunsOnThePrime` 30.5 |
| 2 | after | 21.2 | 20.9 | `TestFinalizeQueue_BatchLeavesOutRuns` 9.1 |
| 3 | after | 17.9 | 40.8 | `TestFinalizeQueue_BatchLeavesOutRuns` 21.8 |
| 4 | base | 22.4 | 25.9 | `TestParentPush_PlainRunsOnThePrime` 22.0 |

The machine was shared with other work, and the spread within each side is wider than any difference between them.
The summed time of all top-level tests was 313.6 s in run 3 against 161.1 s in run 2, which points to contention.

What does show a cut:
the two scenarios with a refused board push took 7.3 s each in the diagnostic run on the base and 0.4 to 1.8 s after.
The whole of `TestParentPush_PlainRunsOnThePrime` shows no steady cut: the per-test table has it slower after.

### Time per test, setup against run

Each cell is total seconds / seconds outside subtests, with the number of subtests in parentheses.
The time outside subtests is the flow's shared rig setup and teardown;
what a subtest sets up for itself counts as run time.
`none` marks a test with no subtests, whose setup the output does not separate.
A figure below zero comes from rounding in the printed times.
Base is run 4.
After is a separate later run at `90b723859`, at load 14.7, that took 39.9 s in total,
so compare the split within a column, not the times across columns.
The table lists each test that took at least 1 s in either run.

| Test | After | Base |
|---|---|---|
| `TestParentPush_PlainRunsOnThePrime` | 28.3 / 8.14 (12) | 22.0 / 3.27 (12) |
| `TestFinalizeQueue_SingleRunFlow` | 25.2 / 0.10 (6) | 12.2 / 0.06 (12) |
| `TestFinalizeQueue_BisectsAFailedBatch` | 25.0 / 0.20 (3) | 11.1 / 0.07 (7) |
| `TestLocalLanding_FlowOverOneHub` | 24.6 / 2.47 (11) | 7.0 / 1.41 (11) |
| `TestFinalizeQueue_BisectionStops` | 23.8 / 0.09 (4) | absent |
| `TestFinalizeQueue_BatchRecordsAndGuards` | 23.4 / 0.16 (6) | 6.3 / 0.06 (6) |
| `TestFinalizeQueue_SingleRunLockAndBackstop` | 22.7 / 0.10 (6) | absent |
| `TestFinalizeQueue_ActsOnItsOutcome` | 21.3 / 0.08 (6) | 5.0 / 0.08 (6) |
| `TestParentPush_BeamRunsOnThePrime` | 20.9 / 1.94 (5) | 5.4 / 1.16 (5) |
| `TestFinalizeQueue_BatchGivenUpForItsLeader` | 18.5 / 0.21 (3) | absent |
| `TestFinalize_IndexRowOverRealParents` | 18.1 / 0.15 (3) | 7.3 / 0.07 (7) |
| `TestFinalizeQueue_FailureFlow` | 16.9 / 0.14 (7) | 3.6 / 0.05 (7) |
| `TestFinalizeQueue_BatchLeavesOutRuns` | 14.5 / 0.24 (2) | absent |
| `TestFinalizeQueue_BatchMeetsAMovingParent` | 12.4 / 0.28 (3) | 9.2 / 0.10 (6) |
| `TestFinalizeQueue_LandsABatch` | 11.6 / 0.62 (3) | 12.2 / 0.05 (5) |
| `TestLoomVerbsOverABadReedPair` | 10.1 / 2.12 (13) | 5.3 / 0.97 (13) |
| `TestFinalize_IndexRowOfHandLandings` | 7.2 / 0.13 (4) | absent |
| `TestParentPush_ABeamParentsLandings` | 4.9 / 2.77 (2) | 2.3 / 1.45 (2) |
| `TestLoomResumeReconcilesThenRefusesWithoutLiveDriver` | 4.6 / none | 1.8 / none |
| `TestDarnTreeScope_ClassifiesAtEachCall` | 3.5 / 0.73 (10) | 1.0 / 0.19 (10) |
| `TestRecapture_OverRealHub` | 3.3 / 0.45 (2) | 1.1 / 0.20 (2) |
| `TestRecordHistory_OverRealCommits` | 3.0 / 2.82 (6) | 1.4 / 1.24 (6) |
| `TestNewShed_WrapsTheRowsNotifyParentOnNames` | 2.4 / 0.90 (3) | 0.9 / 0.26 (3) |
| `TestParkedGoto_OverRealHub` | 2.4 / 0.47 (10) | 0.9 / 0.18 (10) |
| `TestBeamHub_DecisionSeamsAndTheProjectRecordCommit` | 2.2 / none | 1.1 / none |
| `TestLandingDeps_SeamsOverABeamHub` | 2.0 / 0.22 (3) | 1.2 / 0.37 (3) |
| `TestDriftDeps_RunWhereTheStepsDirResolves` | 1.9 / 1.48 (2) | 1.0 / 0.92 (2) |
| `TestAheadAwait_OverRealHub` | 1.9 / 0.34 (12) | 1.0 / 0.35 (12) |
| `TestWireLanding_FillsTheLandingSeamsPerRecipe` | 1.7 / 0.04 (4) | 0.8 / 0.05 (4) |
| `TestResumeVerb` | 1.6 / 0.10 (41) | 0.4 / -0.03 (41) |
| `TestHubPeersDeps_OverRealHub` | 1.5 / 1.39 (7) | 0.6 / 0.53 (7) |
| `TestAheadCheckDeps_OverRealHub` | 1.5 / 0.72 (3) | 0.8 / 0.44 (3) |
| `TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget` | 1.4 / none | 0.4 / none |
| `TestDriverChoiceSingleSiteInvariant_OnlyLoomcliReadsTheSeedDriverField` | 1.4 / none | 1.1 / none |
| `TestHubEvents_WritingVerbsRecordOneEventEach` | 1.2 / none | 1.4 / none |
| `TestCommitStatusSeam_Real` | 1.1 / 0.11 (14) | 0.5 / 0.03 (14) |
| `TestGatherRuns` | 1.1 / none | 0.8 / none |

## To check by hand

- **The package-level cut is not shown** (`## Measurements`).
  Re-measure base and after on a quiet machine against the 15 s target.
- **The split adds live-hub tests** (`internal/loomcli/finalize_queue_*_test.go`).
  Five flows become ten top-level tests, each over its own hub copy,
  with no decisions moved into I/O-free rows and no hub shared between them.
  Check that this trade is acceptable while the package-level gain is unshown.
- **The setup-against-run split is partial** (the per-test table).
  It separates only time outside subtests, and says nothing of setup for tests without subtests.

## Merge danger

**Door:** two-way
**Blast radius:** hub
