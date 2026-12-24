---
dispositions:
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Round 2 fixer report

## Changes

### F8 — commits `9f918dff9`, `395b8b84f`

- Removed the row "set-status to draft by a user after a null while the run goes on", its `clearedUnderRun` field and its setup from `internal/boardengine/runlock_test.go`.
- `TestBattenCancelFlowAcrossEveryRunShapeOverOneHub` now drafts `cancel-deleted-on-disk` through `hubboard.Config` after its status is cleared, and requires a `*RunDraftError` and a status that stays cleared.
- Both unverified facts hold: `hubboard.Config` loads over the fixture's prime, and the moved assertion fails without the seam.
- Red-check, tier1: with the `cfg.RunUnfinished` line removed from `setLayoutSeams`, `BlockedRunWithNoPair` failed with `draft of "cancel-deleted-on-disk" under its run error = <nil>`.
- `395b8b84f` sorts the imports of that test file.

### F9 — commits `008f15ecb`, `836439f18`

- `planOwnerWrite` leaves a draft task unwritten by a claim and returns it; `writeOwners` and `SetOwners` pass it on as `OwnerWrite.Drafts`.
- `claimBoardEntry` refuses the row when `Drafts` holds the slug.
- `battenCommitStatusDeps`' `SetBoardStatus` writes a Worktree-Create status through `ClaimRunStart`.
- Tests: a row in `TestOwnerWritePlan`, a row in `TestWire_CreateWorktreeClaimsTheBoardEntry` and an assertion in `TestBattenCommitStatusDeps_SetBoardStatusWritesTheRunsEntry`.
  The last two go beyond the finding's `fix`: each guards a site where a draft would be lost.
- The finding's unverified fact was false for two tier0 tests, the last two named above:
  each seeded a task and never released it, and a filed task is a draft.
  Both now release the seeded task, as a start requires. The tier1 run of `internal/battencli` and `internal/boardengine` passed.
- Red-check, tier0, all three sites broken at once: each of the three tests failed
  (`drafts = []; want [alpha]`, the wire row reached the fabric config error, the draft task's status was overwritten).
- Updated the bullet on the claim in `_lym/landing/summary.md`, which said the cross-machine case was left alone; `lym loom validate-description` passes.

### F10 — commit `a4ef536be`

- `RunDraftError.Error` keeps "which leaves the entry a draft" for a run status.
  For any other status it says the cancel leaves the status as it is, and to set the entry to draft again after it.
- No test added, as the finding asks.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `OwnerWrite` type comment omits the drafts: fixed (`836439f18`).
- fix-code-consistency, LOW, `commitstatus.go` header omits the draft exception: fixed (`836439f18`).
- fix-code-consistency, LOW, `docs/overview.md` names only the first claim: fixed (`836439f18`).
- fix-proposal: no findings.

`836439f18` carries a `Loosened-Check` line for the F8 row's move:
the cancel flow asserts the error type and the cleared status, not the message texts or a byte-identical `board.json`.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
