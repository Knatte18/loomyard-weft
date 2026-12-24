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
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1** (`602c99641`): `TestFreshStartCommitsWorktreeCreateThroughTheSeam` claims through `ClaimRunStart` on a real board without git, and checks the entry's status after the refused start and after the released one.
  Red-checked at tier0 with the `claimFreshStart` call removed from `seedAbsentStatus`: both subtests failed with "of a draft entry = <nil>".
- **F2** (in `71c79b901`): `RunDraftError` says the pause needs the run's pair and the cancel ends the run at any row.
- **F3** (in `71c79b901`): new `boardengine.Config.RunUnfinished` seam, read by `checkRunDrafts`.
  `hubboard` sets it from batten's status file over the prime, resolved with `hubgeom.PrimeWithoutGit`.
  The fix's two unverified points are settled so: an unreadable status file, or a prime that does not resolve, counts as a run and is logged.
  The status file is read with no lock, since a start holds its status lock while it takes the board's write lock.
  The new `TestRunLock` row clears the status with `SetStatus(nil)` after seeding.
  Red-checked at tier0 with the seam clause removed from `checkRunDrafts`: the row failed with "err = <nil>, want ErrRunLocked".
  No test covers `hubboard`'s reading of the status file or its wiring of the seam.
- **F4** (`ffb32904f`): a status write that fails after the claim names the re-run and the cancel, and the comment above the claim is corrected.
- **F6** (`219a73a03`): the `KindBusy` comment names the unreleased entry, as a sentence of its own to satisfy the comment lint.
- **F7** (in `71c79b901`): the sentence opens with "The refusal of a scope change".
- **Self-check follow-up** (second F3 commit): for a `done` entry the draft refusal names `lym batten run` instead of the pause and the cancel.
- `_lym/landing/summary.md` is updated for F1, F2 and F3, and `lym loom validate-description` passes.

Each commit's `lym gate test --guards` call passed.
During the F2/F3/F7 work the farm was disconnected for a while; no run was moved to another host.

## Self-check

- fix-code-consistency, LOW, the change description was stale after F2 and F3: fixed.
- fix-code-correctness, LOW, the refusal of a draft on a `done` entry offered a cancel that a landed run refuses: fixed with my own change to the message; the refusal itself stays.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
