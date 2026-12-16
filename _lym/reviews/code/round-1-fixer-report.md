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
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: the re-adoption passes the reviewed branch as `OriginBranch`, and `readBranches` lets it win.
  A review pair that is not live gets a cancel way forward that says origin's branches stay, at any row.
  The add test uses a slug other than the branch's last segment and asserts which records branch the refusal names,
  since the refusal alone passed with the code broken.
- F2: a review record in batten's run directory, written before the add, committed with the status,
  written back by a failed done-run clear, and read by `IsReview`.
  The status commit did not carry a new file by itself; `battenRunCommitPaths` now names it.
  `PATTERN-run-records` lists no record of this kind and is unchanged.
  Limit: `lym batten cleanup` removes the run directory and this record with it.
- F3: the review flow test files its entry through the board's writer; `SetStatus` admits a run status from draft.
- F4: the head test reads four recorded answers under `internal/reviewtask/testdata`; no row was dropped.
- F5, F11, F17: the board's label constant, a profile lookup before the first write, and `refs/heads/<name>`.
- F6: the mark is read under the teardown lock, and the resume, the dobby's listing and the catch-up push ask `IsReview`.
- F7: a review's records branch is set aside locally and gets no step on origin.
- F8: the owner archive and the hand-over push no tag of a review pair; its forced removal takes a snapshot.
- F9: `sampler.land` is answered by a wrapper in `loomcli`; `seededSettings` and its test are gone.
- F10: the teardown row reads a review pair as not level with no network read.
- F12, F15, F16, F18, F20, F21: as proposed.
- F19: the subject read runs on its own goroutine, one at a time.
- F22: as proposed, with the two help texts reworded to stay under the 2000-byte cap.
- F23: the description is corrected, its Testing paragraph states the test state, and the blast radius reads `runs`.

### Commits

The findings are committed in groups by shared files, followed by one test tightening and one commit for the self-check.
The first group was gated as a whole before its commits, not commit by commit.

### Red checks

Each was run with the covered code broken and failed, then passed once restored.

| Test | What failed with the code broken |
|---|---|
| `TestAdd_WiresAPairAndRollsBackAFailedOne` | refusal named the slug's records branch (F1); review pair read ahead (F21) |
| `TestPruneAndCleanup_RemoveAStalePairThenArchiveItsOrphanBranch` | re-make refused; records branch deleted on origin |
| `TestOwnerPreflight_GoneTaskWorktree` | review way forward absent |
| `TestReviewTask_PairStandsWhileOriginHoldsTheBranch` | pair removed by the row (F10); author's branch deleted by the clear (F2) |
| `TestClearDoneRun_FinishesTheRemovalOfARunWhoseRecordsCommitFailed` | review record not written back |
| `TestBattenRunCommitPaths` | review record not staged |
| `TestCleanupSweep` | a remote job was handed over |
| `TestHandOverFlows` | a review's sides were archived |
| `TestArchiveOwnerTips_CoversTheWorktreesOwnPairAndTheRunsUnderIt` | review tags on both origins |
| `TestWire_SamplerRecipe` | written `land: false` was read |
| `TestFile` | unknown profile and `refs/heads/7` not refused as expected |
| `TestHeadOf` | fork rows read as same repository |
| `TestBuildView` | review shown as capped |
| `TestSamplerSession_SubjectGone` | session did not end; wake blocked on the read |

The guards on the pusher starts and the catch-up push (F6) have no test of their own.

## Self-check

All three forks returned a report.

- fix-code-consistency 1, MEDIUM, placeholder left in the description: fixed.
- fix-code-consistency 2, MEDIUM, recipe comment names the removed seeding: fixed.
- fix-code-consistency 3, MEDIUM, `docs/overview.md` names the removed seeding: fixed.
- fix-code-consistency 4, MEDIUM, the catch-up push lacks the F6 guard: fixed.
- fix-code-consistency 5, LOW, `pairteardown` package doc stale: fixed.
- fix-code-consistency 6, LOW, teardown comment overstates: fixed.
- fix-code-consistency 7, LOW, the cancel path can lose the review record: disputed, see below.
- fix-code-correctness 1, MEDIUM, the sweep's engine half has no test: fixed.
- fix-code-correctness 2, MEDIUM, a re-made review with a deleted origin branch refuses for good: fixed differently.
  The add no longer refuses when the local branch stands, rather than the stop being made permanent.
- fix-code-correctness 3, LOW, same as fix-code-consistency 6: fixed.
- fix-proposal 1, MEDIUM, same as fix-code-correctness 2: fixed differently, as there.
- fix-proposal 2, LOW, the sweep misses a review whose add was killed before its record: deferred, see below.

The consistency fork did not rerun the sets of F1, F3, F4, F5, F11, F12, F15, F16, F17, F18, F19 and F21.

## Disputed

- fix-code-consistency 7, premise false.
  The cancel removes the records before it clears the claim, so after a failed records commit the run still holds
  the board entry, the board refuses to remove a held entry, and `IsReview` still answers from that entry.
  Evidence: `internal/battencli/cancel.go:591`, `internal/battencli/cancel_test.go:515`.

## Deferred

- fix-proposal 2: `lym fabric cleanup --apply --remote` reads only the records branch's own origin record.
  An add over a named branch that is killed before that record, with both worktrees then removed by hand,
  leaves a records branch the sweep treats as ordinary, under the author's name.
  Closing it needs the parent to decide between a seam through which fabric reads batten's run record,
  and writing the review mark before the records branch is made.

## Rulings
