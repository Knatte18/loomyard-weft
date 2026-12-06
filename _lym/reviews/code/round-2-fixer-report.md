---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "Took choice (a) of the fix for the budget-only bisection prefix, the first-gate memory-pressure stop and the PushNow check. The reed-session resume check stays loosened, as the fix allows while the test stays at tier1. No measured cause for it can be taken here: it needs a run of the old test at its pre-change commit e004b2495, which no fixer can make."
---

# Fixer report, round 2

F1 is a `decision`-class finding held by the parent, so it is left out.

## Changes

Commit 2e93675d7, `loomcli: fix F2`.

- `internal/loomcli/finalize_queue_bisect_test.go`: added two phases to `TestFinalizeQueue_BisectsAFailedBatch`, each on fresh slugs after `q.clearQueue()`.
  - `ABudgetOnlyBisectionPrefixGivesUpTheBatchWithNoFailedOutcomeOrFixer` asserts 3 gate runs, 0 fixer runs, the leader alone on the parent and empty outcomes for the members.
  - `AMemoryPressureStopOnTheFirstGateHaltsTheLeaderWithNoBisection` asserts a landing stop, 1 gate run and empty outcomes.
- `internal/loomcli/landlocally_integration_test.go`: the landing key's `PushNow` assertion moved out of the `ALandLocallyCallWaitsForThePairPushLockAndKeepsTheHeldRecords` step.
  It now sits in `AFirstLandingWithoutSquashIsATrailerMergeAndPushesNothing`, the first step whose landing records the landing key's `PushNow` (`internal/runpusher/parent.go:805`).
  The pair entry's `PushNow` check stays where it was.
- `_lym/landing/summary.md`: dropped the two "Weaker or dropped checks" bullets for the budget-only bisection and first-gate stop, and for `PushNow`.
  The Times note on figures measured before the phases came back now names the two new phases.
  `lym loom validate-description` passes.

Red-checks, each run through `lym gate test --tier 1`, with the break restored and `git diff` showing only the test files afterwards:
- `ABudgetOnlyBisectionPrefixGivesUpTheBatchWithNoFailedOutcomeOrFixer` failed with the `batchGateBudgetOnly` case of `bisectBatch` (`internal/landingshed/finalize_batch.go`) recording a blame instead of giving up.
- `AMemoryPressureStopOnTheFirstGateHaltsTheLeaderWithNoBisection` failed (2 gate runs, wanted 1) with the `batchGateUnjudged` case of `leadBatch` returning no halt.
- `AFirstLandingWithoutSquashIsATrailerMergeAndPushesNothing` failed on the new `PushNow` assertion with `entry.PushNow = true` removed from `internal/runpusher/parent.go`.

## Self-check

- fix-consistency, LOW: the Times note did not name the two new phases. Fixed, as proposed.
- fix-proposal, LOW: the same stale Times note. Duplicate of the finding above, fixed there.
- fix-code-correctness, LOW: the moved `PushNow` assertion no longer pins a later landing, and the commit has no `Loosened-Check` trailer. Not changed: the assertion moved to another step of the same test on the same behaviour, and the earlier trailer already records that the landings share one ledger. A measured cause needs a run at the pre-change commit, so the parent may rule on it.
- fix-proposal, LOW: the same `PushNow` trailer point. Duplicate, handled as above.
- fix-proposal, LOW: the reed-session loosening keeps its structural reason. Deferred, see below.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

- F2, the reed-session check of `TestLoomResumeReconcilesThenRefusesWithoutLiveDriver` (e004b2495): its Loosened-Check trailer still holds no measured cause.
  What would close it: the parent either moves the test back to tier2, or accepts the structural reason.
  A measured cause needs a run of the old test at e004b2495's parent, a build of another commit that no fixer can make.

## Rulings

None.
