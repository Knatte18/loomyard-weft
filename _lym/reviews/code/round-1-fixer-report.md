---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed import of internal/fabriclayout into dobbyengine is refused by the package's import allowlist (internal/dobbyengine/seam_enforcement_test.go), so hubgeom now tells dobby the trimmed name through a new Geometry.HubName field."
---

# Fixer report, round 1

## Changes

Commit `aa9e5a7de`, `dobbyengine: fix F1`.

- F1 (fixed differently): `Geometry` gains `HubName`, the hub's name without its directory suffix.
  `DobbyGeometry` in `internal/hubgeom/dobbygeom.go` fills it, and the tenter budget alert prints it instead of the base of `HubRoot`.
  The proposed change was made first and failed `TestToldGeometryInvariant_AllowlistOnly`.
  The package takes every name from its caller, so the allowlist was left as it is.
- Tests: the harness in `internal/dobbyengine/tenterbudget_test.go` sets `HubName` in place of `HubRoot`, and `TestDobbyGeometry` asserts `HubName`.
- Red check, `TestAlertTenterBudgets` (tier0): with the alert printing `HubRoot`, its four subtests that compare the attribution failed.
- Red check, `TestDobbyGeometry` (tier0): with the suffix left untrimmed, all three subtests failed on `HubName = "some-hub-LYMHUB"`.
- Gate: `lym gate test --guards ./internal/dobbyengine ./internal/hubgeom` passed, and the comment lint passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
  It remarked, outside its findings, that `Location.RepoName` already holds the trimmed name; the explicit trim is correct and stays.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
