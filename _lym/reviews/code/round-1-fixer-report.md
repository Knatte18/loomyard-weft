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

- F1 (`internal/planglyph/alphabetscan_enforcement_test.go`): `alphabetReferences` matches every local name of the glyph import and, under a dot import, bare identifiers.
  A selected name (`other.Python`) is not counted under a dot import.
  Added the `Detector` rows `ADotImport` and `TwoNamesForOneImport`.
  Red check: both failed against the old function in tier0 (`[]` for want `["CSharp"]`, and `["Python"]` for want `["CSharp" "Python"]`).
- F2 (`internal/batcher/dag.go`): `Batch`'s doc comment no longer says C#.
- F3 (`_lym/landing/summary.md`): blast radius is `loom`; `lym loom validate-description` answers ok.

Tier0 passes for `./internal/planglyph` and `./internal/batcher`.

Gate repair: the verify run failed `TestGofmt_ModuleFilesAreFormatted` on a detector row of the scan test.
Formatted the file with `lym loom fmt`; that test and `TestGlyphAlphabets_StayInTheAlphabetRegistryAndPlanKinds` pass in tier0.

## Self-check

- fix-code-correctness, LOW, a declared or keyed `CSharp` counts under a dot import: fixed differently.
  The matching is unchanged and the doc comment now states this, because skipping keys would miss a real reference used as a map key.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
