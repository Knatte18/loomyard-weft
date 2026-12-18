---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1, commit `43c4da7c1`: `internal/gatecli/doc.go` now says a scope-own key reads the change from the parent merge base, names the changed tests it leaves unrun,
  and takes the edited tier unless the call takes explicit targets, where a `--guards` call names none.
  The text is the proposed one, split over lines to pass `lym loom lint-comments`.
  `internal/gateslot/template.yaml` drops "of another tier" from the darn-write and code-burler-fix clause.
  `_lym/landing/summary.md` takes the proposed sentence and design-decision bullet; `lym loom validate-description` answers ok.
  That file lives in the `_lym` repository, so it is not in the commit.
- F2, commit `bfb2fd67c`: `pattern/PATTERN-test-only-code.md` gains the line after the marker line saying every hub of this repository declares `gate.gates.darn-guards`.
  The marker and `internal/gateslot/template.yaml` stay as they were.
- Gate: `lym gate test --guards ./internal/gatecli ./internal/gateslot` passed (tier0, vet, guard tier0 and guard tier1, no failures).
- No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: returned, no findings.
- fix-code-consistency: returned, no findings.
- fix-proposal: returned, no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached this round.
