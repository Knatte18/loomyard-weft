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
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed-differently
    reason: "TestRefuseDirtyWeftWorktree_AbsentIsNotARefusal was deleted under F1 instead of renamed, since TestRemove_FinishesPairWithBothWorktreesGone probes an absent sibling; the other test was renamed as proposed."
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

# Fixer report, code review round 1

All 17 findings are fixed.
`lym gate test --tier 1` on `internal/fabricengine`, `internal/fabriccli` and `internal/fabriccore` passed with 0 failed (155 skipped) after the last edit.
I ran no push.

## Gate repair

The comment gate refused four comment lines the round had added, for wrapping inside a sentence.
They are rewritten as one sentence per line in `1f616eb05`, with no code change:
`internal/fabriccore/teardownjob.go`, `internal/fabriccore/teardownjob_test.go`,
`internal/fabricengine/ownerarchive_integration_test.go` and `internal/fabricengine/remove_records_integration_test.go`.

## Changes

- **F1.** Fabric test code now shrinks over the range, by a small margin:
  `git diff --numstat 19878881c` over the test files of `internal/fabriccore` and `internal/fabricengine` gives 2585 added and 2639 deleted, 54 lines fewer than the base.
  The deleted tests, their holders, the kept tests' rules and the `Loosened-Check:` lines are in commit `7d4e68fee`.
  One deletion of that commit was reverted in `ab82a03b1` (see Self-check).
  The rules listed for the destructive-gate and teardown-lock integration tests rest on their names and doc comments; I did not judge those bodies for deletion.
- **F2.** `removeRun` and `teardownRun` keep the failed read's error and return it, texts unchanged.
  `gitexec.IsTransportFailure` is asserted in the unreachable-origin child row and in `TestRemove_ReturnsPairNotFoundWhenNothingRemains`.
  The `pushOwedTagsByRule` return has no assertion of its own.
- **F3.** `readUnderLock` no longer reads the records tip.
- **F4.** Assertions added to the origin-only sibling test (`remote=false` first) and a diverged-origin row in `TestRemove_LeasedWeftDelete`.
- **F5.** The prune seam test plants the stray directory and asserts `PairSlugs`, the phases, the Unowned entry and the surviving file.
- **F6.** `installUpdateHook` restored, with a refused-records-branch-push row.
- **F7.** The containment row and the code-branch-name row added to `TestReadOwnerArchives`.
- **F8.** `Loosened-Check:` lines in `7d4e68fee`; more in `ab82a03b1`.
- **F9.** New rule `fabriccore.SettleGonePair` with `SettleResult` and the table `TestSettleGonePair`; `SettleGonePairTeardown` runs it.
  The record is read in a pre-lock phase, so a slug with no record still takes no lock.
  `refuseWhenNothingRemains` had no caller left and is removed.
- **F10.** New field `FieldPairMerge`, asked after the not-found refusal.
- **F11.** `Prune` lists the worktrees, registers the regeneration, then calls `readPrune`.
- **F12.** The remote-warp reader runs the landed check only when fields are named.
- **F13, F14.** The discard row holds its own tip's tag; the three walks assert their phase requests.
- **F15, F16, F17.** Test rename, dead parameter removed, line numbers dropped.

## Self-check

- fix-consistency, LOW, settle reader returns plain errors: fixed differently.
  The `snapshotRead` contract comment was corrected instead of wrapping the errors:
  a wrapped transport failure would be recorded as a read failure `SettleGonePair` does not read, and the rule would ask for the same phase again.
- fix-consistency, LOW, prune test file header: fixed.
- fix-consistency, LOW, `teardownjob_test.go` header: fixed.
- fix-code-correctness, LOW, plain apply run unchecked: fixed.
- fix-code-correctness, LOW, nothing shows the hook refused: fixed differently.
  The row asserts the branch is unmoved; the proposed `!= tip` also holds when the hook never runs, since the branch is then deleted.
- fix-proposal, MEDIUM, merged prune test looser than the deleted one: fixed.
- fix-proposal, MEDIUM, two-repository after-checkout row removed: fixed, the row is restored.
- fix-proposal, LOW, settle reader returns plain errors: fixed differently, as the first fix-consistency line.
- fix-proposal, LOW, `walkRemoval` models a tip read before the commit: fixed.
- fix-affected-set, MEDIUM, earlier removed base tests without trailers: fixed in `ab82a03b1`.
- fix-affected-set, LOW, other stale line citations: fixed for the `prune.go` and `cleanup.go` ones.

## Disputed

None.

## Deferred

None.

## Rulings

None.
