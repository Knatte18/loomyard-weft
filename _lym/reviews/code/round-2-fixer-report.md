---
dispositions:
  - id: F1
    disposition: fixed
---

# Round 2 fixer report

## Changes

- F1 (commit `dee4b3eb6`): the README's Settings table has a `Hub max runs` column beside `Max runs`.
  Every row holds the same value, the rows of beams not read on this machine included, or `not read` when the cap did not read.
  `hubSettingsLine` no longer names the cap.
  The Settings paragraph of `internal/boardengine/doc.go`, `docs/overview.md` and `_lym/landing/summary.md` agree,
  and the summary's design decision arguing for the hub line is removed.
  `lym loom validate-description` passes.
- Self-check (commit `8f05c5375`): comment corrections in `internal/boardengine/beammodes.go` and `internal/boardengine/doc.go`.

`lym gate test ./internal/boardengine ./internal/hubgeom` passed after F1, and `lym gate test ./internal/boardengine` after the self-check edits.
One further comment wording change in `doc.go` followed that run; `go vet ./internal/boardengine` passed on it.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, `unreadBeamText` comment and the left-out-beam sentence in `doc.go` did not except the hub cell: fixed as proposed.
- fix-consistency, LOW, `doc.go`'s bold and italic rule did not hold for the hub cell: fixed.
- fix-proposal, LOW, `unreadBeamText` comment and the left-out-beam sentence: fixed (duplicate of the first consistency finding).
- fix-proposal, LOW, `doc.go`'s bold, italic and unread-cell sentences did not hold for the hub cell: fixed.
- fix-affected-set, LOW, `unreadBeamText` comment: fixed as proposed (duplicate).
- fix-affected-set, LOW, `doc.go`'s left-out-beam and bold and italic sentences: fixed (duplicate).

## Disputed

None.

## Deferred

None.

## Rulings

None.
