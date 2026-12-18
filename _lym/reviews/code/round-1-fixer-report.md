---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The clear now happens in the blocked persist, as proposed. Differences: the clear is asserted in a shedengine test rather than in TestParentLockDeps_*, which is back to asserting what the seam reports; the seam is named PauseRequested again since it no longer writes; DependencyAwait rows also set the flag, which the finding did not name."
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
---

## Changes

- **F1.** `shedengine.OutputPointer.ClearPauseAfter` is new.
  The blocked persist of a `Halt` Stuck that sets it clears `pause_after` and `pause_after_by`, only while `pause_after` names the halted row.
  `parentGuard.ensure` returns a paused wait's reason with `parentlock.ErrPaused`;
  `lockEnding` (both `Finalize` sites) and the `DependencyAwait` row turn that into a halt that sets the field.
  The finding's unverified part: the parent-merge rows' caller built a Stuck without `Halt`, so it now sets `Halt` for this case.
  `internal/loomshed`'s import allowlist gains `internal/parentlock`.
  The `finalize.go` ratchet entry is lowered to the file's new length.
- **F5.** An empty holder slug gets the queue wording, with a new row in `TestParentGuard_EnsureReasonsAndErrors`.
  The fixture the finding left unverified can be built from a queued ticket on a freed lock.
- **F2.** `contracts/specs/loom-status-spec.md` states the halt that clears `pause_after`.
- **F3.** The `Status` field-ownership comment names that halt.
- **F4, F6.** `_lym/landing/summary.md` gains a `## Not run` section, and its design bullets describe the new write.
  `lym loom validate-description` passes.

Red-checked in tier0, each failing with its code broken:

- `TestStep_HaltStuckBlocksAtRowDespiteOnStuckAndSpendsNoBudget`: `pause_after` stayed `Gate`.
- `TestGuardedRows_PausedLockWaitHalts`: the Stuck did not spend the pause.
- `TestParentGuard_EnsureReasonsAndErrors`, the queue row: the reason read `held by ,`.
- `TestDependencyAwait_Call_Stucks`, the pause row: `Halt` and `ClearPauseAfter` were false.
- `TestParentLockDeps_PauseAfterTheWaitingRowEndsTheWait`: the seam reported false where true was wanted.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, `persistTransient` comment false after F1: fixed as reported.
- fix-code-consistency, LOW, summary still says the way forward waits for a named holder: fixed as reported.
- fix-code-consistency, LOW, test comment does not open with the test's name: fixed as reported.
- fix-proposal, LOW, `## Not run` omits that a later call ran the test: fixed with a sentence saying it ran and passed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
