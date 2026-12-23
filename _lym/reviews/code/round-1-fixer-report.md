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
    disposition: fixed-differently
    reason: "The bypass push now drives the beam pair after `AddParentForksFromThePair`, the finding's own fallback, instead of committing on the prime. `pushSideDetached` and `pushClassified` hold no check for the prime, so the proposed change passed, but it made the test require a push of the prime's code branch, which `pushanchored.go` never owes and the next step asserts is never pushed."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

- F1: `TestCommand_Anchor` forks a child before the move and asserts its committed marker and anchor stay `.`.
  Red check: a move that also rewrote and committed the child's marker failed both assertions.
  The same break also failed the second-clone subtest, which has no child.
- F2: new step `PushTakeoverAndOriginReadsRefuseAnUnsetSeam` in `TestCommand_PushAndSyncFlow`.
  Red check, with the refusal removed from the code:
  `PushPairAnchored` and `CoalescePushRequest` rows returned nil and origin's records tip moved;
  `TakeOverRun` panicked on the missing seam, which fails the flow;
  the `ReadUpstreamTakeover` codec row and both `OriginCodeTip` rows returned nil.
  Not red-checked: the `OriginRunStatus` row.
  `originStatusBytesAtTip` refuses the same seam, so that row, and the `ReadUpstreamTakeover` paths row,
  hold while either of the two checks stands.
- F3: new step `ReconcileOriginLeavesThePrimeUnderItsRunLock`.
  `@{upstream}` is set in the prime's records at that point.
  Red check: with `shedrun.LandLock` installed as the prime run lock, the branch outcome and HEAD assertions failed.
- F4: the shortname step records a new name beside a pending board file, and is renamed.
  Red check: `CommitShortname` committing through `Bolt.Commit` failed both new assertions.
- F5: the parent lock is released from a cleanup, and a failed first step ends the test.
  No assertion changed, so no red check.
- F6: the row `ParentWithItsTrackingRefPruned` is back.
  Red check: answering true for `gitrepo.ErrRefNotFound` failed it with `landed runs = [one two]`.
- F7: see its disposition.
  The held-lock step now commits its own code change, since the bypass push sends the beam's earlier one.
  Red check: a push that skipped the code side failed the warp bare assertion.
- F8: `_lym/landing/summary.md` corrected, with the figures restated from the branch's tree.
  The git calls are the `lym test cost` line of the last tier1 run of the package.
- F9: step renamed.
- F10: the unreachable URL is `missing-remote`.

Every break was restored, and the tree was clean at the commit's HEAD afterwards.
The last tier1 run of `internal/fabriccli` passed 103 of 103, and the last `--guards` run passed.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, MEDIUM, the bypass push required a push of the prime's code branch: fixed (F7 above).
- fix-proposal, LOW, the description did not name the lost checks of a child's `commit` and `merge`: fixed.
- fix-code-consistency, LOW, the description claimed more red checks of the unset seams than were run:
  fixed, the description names what was tried.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
