---
dispositions:
  - id: F1
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1, choice (a), commit `daf70a778` and its self-check follow-up `d8e3b004a`.
  - `Request.DropRunRecord` (`internal/pairteardown/teardown.go`) makes `Teardown.Run` delete the slug's batten run record after a successful removal, whatever state it reads.
    The internal seam became `removeRecord(slug, anyState)`, and `removeRunRecord` (`internal/pairteardown/followup.go`) deletes a cancelled record, or any record with `anyState`, committing on the records side and spawning the push as the cancelled case did.
  - `tearDownLeftover` (`internal/beamcli/dobbydeps.go`) sets `DropRunRecord` for a halted review, so its record leaves the dobby's run list with its pair.
  - A failed deletion with `DropRunRecord` words a manual way forward, since `lym batten cleanup --apply` skips a running record.
  - Tests:
    - `TestTearDownLeftovers_RemovesALandedACancelledAndAHaltedReviewPairAndTheirWorkspaceFolders` (`internal/beamcli/dobbyleftover_integration_test.go`) seeds the review's batten run with `shedrun.WriteSeed` and a running status at Run-Shed, and asserts its run directory is gone.
    - `TestRemovalSeams` has a new row for a running record deleted with any state asked for.
    - `TestTeardown_CallSequence` has a new row for a running record deleted with `DropRunRecord`, and one for the failed-deletion warning of a dropped record.
  - Docs: `internal/pairteardown/doc.go`, the `LeftoverHaltedReview` doc in `internal/dobbyengine/leftover.go`, and the leftover bullet of `pattern/PATTERN-pair-remote.md` now say the halted review's record goes with its pair.
- F4, commit `4b7bbb8c6`: the settle bullet of `pattern/PATTERN-pair-remote.md` now says a request marked landed marks the entry done whatever batten's state reads, as `settleClaim` does, and scopes the `running` clause to the settlement read from batten's state.

Red-checks, each run through `lym gate test` and shown failing with the covered code broken, then restored with `git diff` empty:

- `TestTearDownLeftovers_RemovesALandedACancelledAndAHaltedReviewPairAndTheirWorkspaceFolders`, tier 1: with `request.DropRunRecord = true` removed, it failed with "stat the run directory of halted-review = <nil>; want the batten record removed with its pair".
- `TestRemovalSeams` row `RunningRecordIsDeletedAndTheRemovalCommittedWhenAnyStateIsAsked`, tier 1: with the `anyState` guard removed from `removeRunRecord`, it failed with `removeRecord("running-any-state", true) = false, <nil>; want true, nil`.
- `TestTeardown_CallSequence` row `RunningRecordIsDeletedAfterTheRemovalAndGivesNoWarningWhenDropRunRecordIsSet`, tier 0: with `Run` passing `false` to `removeRecord`, it failed on a missing `removeRecord` call and an unexpected warning.
- `TestTeardown_CallSequence` row `FailedDroppedRunRecordDeletionWarnsWithAManualWayForwardTheCleanupCannotTake`, tier 0: with the `DropRunRecord` branch of the warning replaced by `false`, it failed on the cleanup wording where the manual way forward was wanted.

The last `lym gate test --guards` call over `internal/pairteardown`, `internal/dobbyengine` and `internal/beamcli` passed.
`lym loom lint-comments` reports ok.

Not verified, as the review names it: whether origin's records branch keeps the child's blocked status after the local removal.
The commit and push of the record's removal mirror the cancelled case, and no test covers the push.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the `LeftoverHaltedReview` doc and the pattern's leftover bullet omit the record's deletion. Fixed.
- fix-code-consistency, LOW: the "Batten follow-up" section of `internal/pairteardown/doc.go` opened with "leaves the record standing" against its new line. Fixed.
- fix-code-consistency, LOW: stale `RemoveCancelledRecord_` subtest prefix, file header and `removeCancelledErr` comments. Fixed.
- fix-proposal, MEDIUM: the failed-deletion warning for a dropped record named `lym batten cleanup --apply`, which skips a running record. Fixed with a manual way forward and a test row.
- fix-proposal, LOW: the push of the deletion to origin's records branch is unverified and uncovered. Deferred, see below.
- fix-proposal, LOW: the deletion runs with no state check after a single quiet probe. Disputed, see below.

## Disputed

- F1 self-check, fix-proposal LOW (deletion with no state check): ground `every fix worse`.
  The teardown refuses a busy driver, and the removal then takes the pair's worktree, so a run resumed in the probe window has no worktree left to run in.
  A state guard on the record would leave a record the removal made unreadable by every run reader standing, which is the wedged state F1 reports.
  Evidence: `internal/pairteardown/teardown.go:638` (`Run` deletes the record only after `RemovePair` succeeded), `internal/pairteardown/followup.go:58` (`removeRunRecord`).

## Deferred

- F1 self-check, fix-proposal LOW (the push to origin's records branch, and whether origin keeps the child's blocked status):
  the reason is that the fact needs a hub with a real origin records branch, which no test of this round's tiers builds.
  The parent decides whether a test over a pushed records branch is wanted.

## Rulings

None reached this round.
`F5`, the `decision`-class finding, went to the parent and is not part of this report.
