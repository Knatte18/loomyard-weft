---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The squash-merged and never-merged cases are restored as proposed, but the dry run is restored too, against the fix's 'Keep the dry run dropped': cleanup.go passes apply to the task-branch sweep on its own, and no other test caught a dry run that deletes task branches on origin."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The summary states the outcome and names the fallback sites; the board note is not filed, since a board write lies outside this round's write surface (the working tree). The parent can file it from the summary's section 'Lookups still run through git'."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

## Changes

- F1: `CleanupRemoteSweepsAWeftBranchOnlyOriginHolds` again holds the no-board-file run, the set-aside tags and the unlisted names.
- F2: the open-PR step again holds the squash-merged and never-merged branches, and the dry run (fixed differently).
- F3: the two no-origin rows are back as the adopt scenario's last steps.
- F4: the `PushesOffStillOff` row is back.
- F5: the child-fork-across-the-parent's-move subtest is back in `TestCommand_Anchor`.
- F6, F7, F9: `_lym/landing/summary.md` updated; `lym loom validate-description` passes. F7 is fixed differently.
- F8: both research texts credit flows, shared copies and dropped re-tests, and keep `internal/fabriccli` among what stays open.
- F10: the made event is required and the teardown registered before the error check, with the clone error logged first.
- F11: a failed `PushSkippedWhileTeardownLockHeld` ends the flow.

The restored rows raise a whole tier1 run of `internal/fabriccli` from 3,502 to 3,971 git processes (308 passed, 0 failed), a fall of 21 percent from 4,997.
The summary and both research texts carry the new figure.
No check was loosened.

### Red checks

Each break was restored, and the tree held no engine or CLI change afterwards.

- F1: with `runNeed` and `setAsideTagReviewed` returning nothing, the adopted, review-kept and every unlisted-name assertion failed.
  With the empty-board-file refusal disabled and every tag counting as review-marked, the no-board-file and unmarked-tag assertions failed.
- F2: with the merged-PR answer ignored, the squash-merged assertions failed.
  With `readUnlanded` reporting every branch landed, the step failed on the verb's exit code, the delete gate refusing the never-merged branch,
  so the never-merged assertion itself was not reached.
  With the sweep passed `apply` as true, the dry-run assertions failed.
- F3: with the no-origin check removed from `resolveWeftBranch`, the checkout row failed, and the reconcile row failed on its own run.
- F4: with `LandingStands` holding the pair under `SkipPush`, `PushesOffStillOff` failed.
- F5: with `Merge` doing nothing, the child's-warp-commit assertion failed. The child-anchor and parent-marker assertions were not broken separately.
- F10: with the hub walk swallowing the stamp write error, the clone step failed on the nil error.

## Self-check

- fix-code-correctness, MEDIUM, remove scenario's doc comment counts two hubs: fixed.
- fix-code-consistency, MEDIUM, the same doc comment: merged with the above, fixed.
- fix-code-consistency, MEDIUM, no board note filed: deferred; filing it is a board write outside the write surface, and the parent can file it.
- fix-code-consistency, LOW, summary intro contradicts the drop list: fixed.
- fix-proposal, MEDIUM, no test holds the CLI dry run of the task-branch sweep: fixed.
- fix-proposal, LOW, `PushesOffStillOff` does not fail when `SkipPush` leaves the early return: disputed, `every fix worse`.
  The premise holds, but the row would fail only with a board entry that is not done,
  which a landing made with pushes off does not leave (`internal/fabriccli/removelanding_integration_test.go`, the comment above the rows;
  `internal/pairteardown/landingstands.go:25-27`).
- fix-proposal, LOW, a clone that fails before its hub walk no longer prints its error: fixed.

fix-code-consistency also listed F6's set, every assertion the original change dropped, as unchecked; this round did not diff the deleted files for it.

## Disputed

None of the review's findings.

## Deferred

- The board note naming the remaining `remote get-url` and `config --list` call sites (part of F7): the parent files it.
  The sites are `internal/gitrepo/pushdestination.go`, `internal/gitexec/remoteurl.go` and `internal/gitexec/repoconfig.go`.
- Whether the tier1 run of `internal/fabriccli` reaches those fallbacks is unmeasured: no `lym` verb reports git argv for a run.

## Handed to the parent

Nothing.

## Rulings

None.
