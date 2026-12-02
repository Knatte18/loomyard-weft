---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1: `internal/reedengine/doc.go` now says a no-user-bus host logs the cause at Info instead of Warn (commit 9b4ee7054).
- F3: `_lym/landing/summary.md` names `reed` as the blast radius; `lym loom validate-description` returned ok.
  The file sits under `_lym`, so it is not committed.
- F4: the header of `internal/reedengine/panememory_test.go` says the cause is logged at the level it takes (commit 97b3d4c70).

The gate then refused the F4 header line for its length, so it was split into two sentences on two lines in a further commit.

`go vet ./internal/reedengine` passed.
No test or assertion changed, so nothing was red-checked.

F2 is a `decision`-class finding held by the parent; it is left out of this report.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: one doubt, LOW, about the `capPaneMemoryLocked` doc still naming Warn.
  The fix-affected-set lens read `panememory.go:28-37` and found the Info case stated there, so the premise is false and nothing changed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
