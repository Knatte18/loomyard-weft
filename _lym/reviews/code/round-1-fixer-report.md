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
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The own tag moved into removalWorktreeActions as proposed, but recognising it by target alone would also match the main archive tag when both tips are equal and would then drop ArchiveTag from the result, so a new separateOwnTip returns empty in that case. The proposed keeping of the failed-tag handling in Removal was not needed: a failed tag ends the removal through the switch's default, so the own-branch block there was removed."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Fixer report, round 1

## What changed

- **F1** (`fab3d0ade`): `removalOwnBranches` answers each own delete not yet tried, so a kept own records branch no longer skips the own code delete.
  `RemoveResult.OwnSiblingBranchKeptReason` names why the records branch stayed.
- **F4, F5, F10** (`fab3d0ade`, `1425dfdae`): the own records tag runs before any worktree removal.
  `TestRemoval` gains rows for a failed own tag, a kept own records branch and a refused own code branch.
  The last one also asserts the gate fields of the own code delete, which the walk's lines leave out.
- **F2, F13** (`65a938522`): the `lym fabric remove` envelope prints the own-branch keys, and the package doc and help text describe them.
- **F12** (`0b4f8357e`): the pending record keeps `then_weft_tip`.
  `PendingWayForward` was read as the finding asked: it prefixed one push, so it now takes several and prefixes them in order.
- **F6** (`a8571219e`): the pusher reads the parent's head before the `AheadByOnly` judgement, and `ResetParentToOrigin` refuses a branch found at another head.
  On the unverified lock: `internal/parentlock` offers `Store.TryAcquire`, which the pusher could hold across both steps.
  The fix does not take it, so a landing made between the final head read and `git reset --keep` is still not covered.
  The refusal's way forward was reworded, since a tracked change is no longer its only cause.
- **F3** (`df652e42e`): a subtest of `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver` hands over a pair that merged in another run's unpushed landing.
  The hub fixture does let that commit sit unpushed.
  Its first form exceeded the package's cap on fixture builder calls (67 over 64).
  It now uses the file's own helpers (`mustGit`, `refAt`, `fabricengine.Open`), which the cap does not count; it still builds one more hub.
- **F7, F9** (`_lym/landing/summary.md`, uncommitted): Door `one-way`, blast radius `origin`, and the corrected `/usr/bin/time` sentence.
  The description was also brought up to date with F1, F6, F10 and F12, and `lym loom validate-description` passes.

- **Gate finding, wrapped comments** (`e4df18b5a`): three comments this round added broke a line mid-sentence,
  in `internal/fabriccli/doc.go`, `internal/fabriccore/removal.go` and `internal/fabriclayout/origintypes.go`.
  Each is rewritten with its breaks at sentence ends.

## Checks

The fast tier and tier 1 passed on the changed packages with every review and self-check fix in place.
After the comment repair, which changes comments alone, the fast tier passed on its three packages.

Red checks, each run with the covered code broken and then restored:

- `TestRemoval/AKeptOwnRecordsBranchStillTriesTheOwnCodeBranch` failed on the walk with the own deletes stopped after a failed one.
- `TestRemoval/AFailedOwnTagEndsBeforeAnyRemoval` failed on the walk and `RemovalFailure` with a failed tag handed over; `AFailedTagEndsBeforeAnyRemoval` failed too.
- `TestRemoval/ARefusedOwnCodeBranchIsKeptWithItsReason` failed on the action assertion with the own code delete's `Dirt` changed.
- `TestRemoveFields/OwnBranchKeys` failed with the `own_branch_kept_reason` key renamed.
- `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver/LeavesTheParentHoldingAnotherRunsLandingThePairMergedIn` failed with the other-landing read emptied: the parent was reset.
- `TestDestructionGate_RefusesOrActsPerCheck/ParentResetOfABranchMovedSinceItWasJudgedIsRefused` failed with the head comparison disabled.

No test covers the order of the head read and the judgement in the pusher's seam, the two-push way forward of F12, or the added kept reasons in `pairteardown`.

## Self-check

- fix-code-correctness, MEDIUM, no test of the moved-head refusal: fixed (`5d5d7b669`).
- fix-code-correctness, LOW, equal tips list one push twice: fixed (`0df5fbeed`).
- fix-consistency, MEDIUM, description overstates when the way forward pushes the follow-up's tag: fixed by narrowing the sentence.
- fix-consistency, LOW, equal tips list one push twice: fixed (`0df5fbeed`).
- fix-consistency, LOW, `TeardownReport.Kept` omits the own-branch reasons: fixed (`227003853`).
- fix-proposal, LOW, equal tips list one push twice: fixed (`0df5fbeed`).
- fix-proposal, LOW, documentation says the whole branch stood on is deleted locally alone: fixed, now naming the code branch (`6845f32ef`).
- fix-affected-set, LOW, `TeardownReport.Kept` omits the own-branch reasons: fixed (`227003853`).
- fix-affected-set, LOW, `docs/overview.md` leaves out the own-branch removal: fixed (`6845f32ef`).

## Disputed

None.

## Deferred

None.

## Rulings

None.
