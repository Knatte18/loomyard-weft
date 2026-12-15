---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1 (commit `9ad9e1c35`): `internal/gatecli/farmdoc.go` now says pair takes the destination the farm machine's record names, the one it keeps or for a record that keeps none the one its directory name carries.
  It also says pair refuses when no record, or more than one, names a destination, and that the background pairing runs once a record names its SSH destination.
- F2 (commit `c7efdab0e`): `internal/farmcore/listener.go` says "names its SSH destination" in the `MachinePaired` field comment and the `JoinDue` doc.
- Both are comment-only changes, so no test was added or changed and nothing was red-checked.
- `lym gate test --guards ./internal/gatecli ./internal/farmcore` passed, and `lym loom lint-comments` returned ok.

F3 is `decision`-class and went to the parent, so this report leaves it out.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
