---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Code round 1 — fixer report

## Changes

Both findings are in commit `888f3aaf5`.

- **F1:** `docs/research/pyt-septim-farm-trial.md` now gives the pytest counts, as a column of the Result table and in a rewritten `## Pytest counts` section.
  The sentence naming the figures' sources now includes the hub's gate run records.
  The index entry in `docs/research/README.md` and the design-decision bullet in `_lym/landing/summary.md` give the counts too.
  The index entry says `76 of 76 on three runs`, since two of those runs had `scope_form: computed` rather than `all`.
  The fact the review left unverified was read in the four `.json` records:
  three hold a `gate_key` (`darn-write`, `code-burler-fix`, `finalize`), and the fourth has `scope_form: targets` and no `gate_key`.
  The table's match therefore does not rest on time order.
- **F2:** the listener's first time now reads `16:52:15 Neve time (UTC+01:00)`.

No test was added or changed, so there is nothing to red-check.
`lym loom validate-description` and `lym loom lint-comments` both passed.

## Self-check

No fork findings: `fix-code-correctness`, `fix-consistency`, `fix-proposal` and `fix-affected-set` each reported none.

## Disputed

## Deferred

## Rulings
