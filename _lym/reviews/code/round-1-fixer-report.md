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

# Fixer-report, round 1

## Changes

- F1, F2 (commit `609d0eadb`): in `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md`, the headline now claims only what runs 3, 4, 9, 10 and 11 show.
  The 16-minute section no longer explains the idle by plain-mode waits and says what held it was not found.
  The line numbers in the review were off; I applied the text at lines 20-22 and 127-128.
  Lines are broken to stay under 120 characters.
- F3: `_lym/landing/summary.md` now says `SHELL` alone fixed `TestEnsureShellWindow_RealTmux` and both variables fixed `TestRepairNames_OnRealPanes`.
  `lym loom validate-description` passes.
  `_lym` is not committed by this round.
- F4 (commit `0d1b0480d`): `docs/research/README.md` indexes the new report in the gate section.
- Self-check follow-up: line 17 of `_lym/landing/summary.md` now reads "two single real-tmux tests", matching the report's narrowed claim.

No test was added or changed, so no red-check applies.

## Self-check

- fix-proposal, LOW: summary line 17 generalised to "single real-tmux tests" — fixed as above.
- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
