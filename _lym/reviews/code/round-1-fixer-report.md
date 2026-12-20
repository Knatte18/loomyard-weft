---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report — round 1

## What changed

- **F1** (`f4bab9ea5`): `TestStatusCommitPathspec` has a row that creates only empty record directories, and its doc comment no longer points at another package's rows.
  The review left the row's strength unverified.
  Red-checked: with the reviews and durable presence checks in `statusCommitPathspec` replaced by an existence check, `only_empty_record_directories` failed, naming `_lym/reviews` and `_lym/loom`.
- **F2** (`239262ae8`, `70ffff8d2`): the `TestRenderChecklist` row for gate lines under an unreadable recipe is restored, since no kept row ran that branch.
  The other removed rows and assertions are named in `Loosened-Check` trailers across both commits.
  Red-checked: with the gate-line loop removed from that branch of `renderChecklist`, the restored row failed on the missing `gate plan 7s` line.
- **F3** (`906e959c7`): `resume_test.go` is removed from the `shedfake` inventory row.
- **F4** (`5bce2dc21`): the blank lines after the card lists are removed in the three `planglyph` test files.

The guard run over `internal/loomcli` and `internal/planglyph` passed before the commits, and `lym loom lint-comments` reported nothing.

## Self-check

- `fix-code-correctness`: no findings.
- `fix-proposal`: no findings.
- `fix-code-consistency`, LOW: the F2 trailers missed rows the same fold commit removed from the decision, decision-replace and closed-scope tests. Disposition `fixed` (`70ffff8d2`).

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
