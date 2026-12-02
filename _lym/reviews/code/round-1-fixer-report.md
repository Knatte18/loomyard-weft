---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1 (commit b744ee69b): `internal/loomcli/arm.go`, the `verifySource` doc line now reads "That run is always whole, since Finalize never narrows a beam's landing on its parent."
- F2 (commit adbca935c): `internal/landingshed/finalize_gate_test.go`, `TestFinalize_ChangeTrustsNarrowing` lost the rows `TemplateBesideGoFile` and `NoMergeBaseRead`, and its doc comment now reads "A beam's landing and a change that cannot be read never narrow."
  No assertion was added or widened, so no red-check applied.
  `lym gate test ./internal/landingshed -- -run TestFinalize_ChangeTrustsNarrowing` ran the three remaining subtests and all passed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings.
- fix-proposal, LOW: the deleted rows were tier-0 coverage of the helper, and the covering rows now sit in a tier-1 test (`verifygate_integration_test.go:70`). Disposition: fixed as proposed, no further change.
  The review asked for the deletion because the rows repeat a behaviour that test already holds, and the testing rules count a redundant test as a defect.

## Disputed

None.

## Deferred

None.

## Rulings

None.
