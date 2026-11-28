---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: added the row `GoneHomeIsForgottenWithNoLandedDesktop` to `TestUpdatePlaces` in `internal/kwinplace/places_test.go`, as proposed (commit baa8e80db).
  `lym gate test ./internal/kwinplace`: 123 passed, 0 failed, 2 skipped.
  The row was not run against the old placement of the clear; that it fails there rests on reading `updatePlaces`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
