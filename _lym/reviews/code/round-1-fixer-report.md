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

- **F1** (commit `8222804f9`): `gotoResumeStep` in `internal/landingshed/verifygate.go` now returns the step without the leading `run `, and its doc comment says so.
  The landing verdict passes `"run "+gotoResumeStep(producer)` to `BudgetAdviceReturning`, so the landing text is unchanged.
  The `gotoResumeWayForward` constant in `internal/landingshed/finalize_dirtyparent.go` is deleted, and its five uses call `gotoResumeStep(finalizeName)`.
  The dirty-parent texts are byte-identical.
  Gate: `lym gate test --guards ./internal/landingshed` passed.
  `lym loom lint-comments` passed.
  No test was added or changed, so no red-check applies.
- **F2**: `_lym/landing/summary.md` now says a budget-only failure of Finalize's landing verify halts the row, and that every caller passes Finalize.
- **F3**: `_lym/landing/summary.md` `**Blast radius:**` is now `gate`.
  `lym loom validate-description` returned `ok: true`.
  F2 and F3 change only a `_lym` record, so they have no commit.

## Self-check

- fix-code-correctness: returned no findings.
- fix-code-consistency: returned no findings.
- fix-proposal: returned no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
