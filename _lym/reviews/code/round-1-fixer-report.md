---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- **F1** (`fc33b3c31`): the machine-key branch of `machineMoveWayForward` in `internal/configengine/layers.go` now ends with `boardDirWayForwardClause`.
  No test added or changed.
- **F2** (`63fa61876`, `986d2cfea`): the Moved keys section of `docs/shared-libs/configengine.md` limits the reconcile way forward to the layers other than the machine layer, and describes the machine layer's unset and set.
  The second commit comes from the self-check and says that the reconcile way forward is the load refusal's.
- **F3** (`b85487357`): the unread-level case in `internal/dobbyengine/intake_test.go` now has a fresh halts note, restores `Intake.Level`, ticks, and asserts one triage line listing `fresh`.
  Red-checked in tier0 with `intakeStep` returning the level error before setting `LineOwed`:
  `TestTriageStep_ListsCoveredNotesByCadenceAndLevel/AnIntakeConclusionOwesALineOnlyWhileANoteIsFresh` ran and failed on both `line owed false` and `triage lines = []`.
  This settles both facts the finding named as unverified: the tick posts the line in the harness, and the case fails with the old order.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: LOW, "the way forward" in the Moved keys section read as covering the `Set` refusal. Fixed as proposed.
- fix-proposal: LOW, the same wording. Merged with the one above and fixed as proposed.

The fix-proposal fork also noted something older than this change, which no finding of this round covers and which is left as it is:
`Set` in `internal/configengine/set.go` builds its moved-key way forward from the layer of the write,
so a machine-layer write of an old name whose new path is not a machine key is told to set the new path in the machine layer.
I read that line and did not run the command.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
