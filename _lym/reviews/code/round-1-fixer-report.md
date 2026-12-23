---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The rejection that is answered and then approved is not listed as removed with nothing in its place, since the kept row \"neither, with a rejection first\" of TestFinalize_GateAndFixer covers it. The checks that F2, F6 and F5 restore are not listed either. The list also names removals the finding did not: the lock being free during a fixer and a fix review, a spent entry resumed over a passing gate, and the resume's queue place and attempt count."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The proposed sentence says a parent ahead of its upstream stops the landing, which syncParent in finalize.go disproves for a parent ahead by owed landing tips alone. The text says \"by more than owed landing tips\" and also names the failed read of the parent's push state, the third row of TestFinalize_LockFreePassStops."
  - id: F13
    disposition: fixed
---

## Changes

- F1: the errored-landing subtest of `TestFinalize_LockRecheckAndLanding` now fails on the second reconcile and checks the lock was held there.
- F2: the escalate subtest reads the attempt record; the failed-start subtest has a fix review row and a fixer row;
  `TestRunAheadAlign` has its failed-start subtest again; the pending-review resume runs under the guard.
  `fakeFixerSeats` has a `startErr` field.
- F3: `TestVerifyGate_PassesOnlyATreeTheVerifyPassed` seeds a stale failure record and checks which rows keep one;
  `TestFinalizeVerify_FailureRecord` checks what the trace is asked for.
- F4: the over-caps subtest checks the kept report names, and the summary drops their loss.
- F5: a paused-lock-wait subtest in `TestFinalize_LockRecheckAndLanding`;
  the file header now covers it, and the test's doc comment is deleted.
- F6: the escalate subtest runs once with `EscalateJudgedFirst` set and checks the prefix.
- F7: the row of a run landed during its pre-verify is back.
- F8: corrected `Loosened-Check` trailers on the fix commits, and a longer removal list in `_lym/landing/summary.md`.
- F10: the `IsAncestor` fake answers by its first argument.
- F11: the `shedfake.MergeShuttle` row names `finalize_integration_test.go` alone.
- F12: both lock-free tests are in the wrong-push group of the summary.
- F13: the three doc comments are deleted.

The summary's test-line figure is recounted.
`lym gate test --guards ./internal/landingshed`, `lym loom lint-comments` and `lym loom validate-description` pass.

### Red checks

Each test below ran in tier 0 and failed with its code broken; the code was then restored and `git diff` was empty.

| test | break | failure |
|---|---|---|
| errored-landing subtest (F1) | no `guard.release` in `landUnderLock` | the parent lock outlived the call |
| escalate subtest (F2) | no `s.rec.Spent--` | record has Spent 1 |
| failed start, fixer row (F2) | record not restored in `fixerrun.go` | record has Spent 1 |
| `TestRunAheadAlign` failed start (F2) | record not restored in `aheadalign.go` | record has Spent 2 |
| pending-review resume (F2) | `FixReview` not cleared in `runFixer` | two fixer sessions |
| `TestVerifyGate_PassesOnlyATreeTheVerifyPassed`, `TimedOut` and other rows (F3) | no `clearFailure` in `recordFailure` | the stale record stands |
| `TestFinalizeVerify_FailureRecord` (F3) | trace asked with the log's path | wrong log reported |
| over-caps subtest (F4) | no `keepLandingReport` in `fixerrun.go`, then in `fixreview.go` | kept names missing, each time |
| paused-wait subtest (F5) | `ErrPaused` case of `lockEnding` disabled | `Call` returns the pause as an error |
| escalate subtest (F6) | `haltRow` passed false | no escalate halt |
| landed-during-gate row (F7) | `landedWhilePreVerifying` answers false | Stuck after a fixer session |
| `TestFixerRun_Outcomes`, moved-tip row (F10) | `IsAncestor` arguments swapped | ends fixed, not pushed |

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, removals still missing from the summary's list: fixed, in the list and in trailers.
- fix-code-consistency, LOW, the lock test file's header and doc comment describe the re-check alone: fixed.
- fix-proposal, MEDIUM, the F12 sentence is false for a parent ahead by owed landing tips: fixed.
- fix-proposal, LOW, the same header and doc comment: fixed, merged with the one above.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
