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

- F1: added the `TestListLanded` row "a time-joined run of the listed slug stays unmapped when another slug's window also claims its landing" (`internal/reportengine/landed_test.go`).
  Red-check: with `mayClaim` forced to return false, the row failed (the landing `L1` was mapped where the row wants it unmapped); restored, it passes and `git diff` of `landings.go` is empty.
- F2: narrowed the agreement claim in `landed.go` (`ListLanded` doc), `doc.go`, and `_lym/landing/summary.md` (joinSlug bullet, new To check bullet).
  The self-check found the same claim in the `Options.joinSlug` doc in `report.go`, narrowed in a second commit.
- F3: `Options.joinOnly` doc in `report.go` now says "Every mapped landing".
- The change description's Tests section now names both `TestListLanded` cases (self-check finding).
- `lym loom validate-description` and `lym loom lint-comments` are clean; `lym gate test ./internal/reportengine` passes (213 passed, 0 failed).

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: `report.go` `joinSlug` doc still claims full agreement. Fixed.
- fix-consistency, LOW: change description says "gains one case". Fixed.
- fix-proposal: no findings.
- fix-affected-set, MEDIUM: same `report.go` `joinSlug` claim, a duplicate of the first consistency finding. Fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
