---
dispositions:
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

# Round 3 fixer-report

## Changes

- F16, option (a), accept the gap: commit `7a1c2bc11` carries a `Pattern-Departure: PATTERN-test-stand-ins` trailer.
  It names `UsageLimitEngine`, `UsageLimitSignalEngine`, `limitWaitEngine`, `limitReadingEngine` and `stopReed`, and the missing usage-limited turn-end recording in `claudeengine`'s corpus.
  The `shuttlefake` row of `docs/research/no-fake-other-modules.md` names the two shuttlefake engines.
  The first row of `docs/research/no-fake-other-modules/shuttle-reed.md` (the `*Reed` row, verdict `real` for `reedengine`) names `stopReed`, and its `fakeEngine` row names `limitWaitEngine` and `limitReadingEngine`.
- F17: `Run` holds `unrecordedUsageWaits` (`run.go`), guarded by `recordMu`.
  `finishUsageLimitWait` appends the ended wait there when its record write fails.
  `beginUsageLimitWait` and `finishUsageLimitWait` fold each held wait into the record through `endOrAppendUsageLimitWait` in their `updateRelaunchRecord` closures, and clear the field once the write succeeded and the record was not terminal.
  `observePause` counts each held wait that `run.state` does not hold ended.
- Tests, `internal/shuttleengine/usagelimitwait_test.go`:
  - New row `AWaitTheRecordNeverTookStillCountsOnceALaterWriteSucceeds` of `TestWait_UsageLimitTheSwitchDoesNotTakeIsWaitedOut`: the directory is read-only through the first wait's end and writable before the second limit; asserts `OutcomeDone`, two re-sends and two ended waits recorded.
  - New `TestRun_ObservePause_CountsAnEndedUsageLimitWaitTheRecordNeverTook`: pins the `observePause` loop directly, since no `Wait` row reaches it without a relaunch mark write.
  - The harness saves the run record before it turns the directory read-only, since without a record on disk the reload falls back to the handle's copy and hides the drop; the fallback branch that covered that case is removed.
- Red-checks, each run through `lym gate test` on tier0:
  - The new row fails with the fold removed from `beginUsageLimitWait`: `Wait() = outcome "timeout", error <nil>; want done, since both waits count for the deadline`.
  - The new row passes with only the `observePause` loop removed: the second begin write folds the first wait into the record. The review's unverified premise, that the row fails once the `observePause` change is reverted, did not hold for that row, so the direct test above pins the loop.
  - `TestRun_ObservePause_CountsAnEndedUsageLimitWaitTheRecordNeverTook` fails with the loop removed: `deadline = ...+120s; want ...+420s, the wait's five minutes added`.
  - Each break was restored before its commit; the diff of the restored files is empty.
- Commits: `7a1c2bc11` (F16, F17, one commit because both change `usagelimitwait_test.go`) and `756f13491` (F17, the direct test and the dead-branch removal).
- The package's tier0 run passes, 1620 tests.

## Self-check

- fix-code-correctness, MEDIUM: the `observePause` loop is unpinned. Fixed: the direct test above, red-checked.
- fix-consistency, LOW: the harness's `!found` fallback is dead since the record is saved first. Fixed: the branch is removed.
- fix-proposal, MEDIUM: the clear runs in a separate lock hold from the fold. No live bug found by the lens: the failure branch that adds an entry runs only on error and the clear only on success. No change.
- fix-proposal, LOW: same as the code-correctness finding on the unpinned loop. Merged with it.
- fix-proposal, LOW: a terminal record leaves the field unfolded and uncleared. Harmless, since a terminal run has no deadline to move. No change.
- fix-proposal, LOW: the F16 rows and trailer agree with the review. No change.
- fix-proposal, LOW: the harness's saved record makes the `!found` fallback dead. Merged with the consistency finding.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
