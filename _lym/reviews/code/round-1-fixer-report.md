---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Code review round 1, fixer report

## Changes

All three findings share `report.md`, so they are one commit, `538a64c7c`.

- F1: `report.md`'s `internal/loomcli, tier1` section now says 12 steps,
  and names the slow pair as the step that makes the board's origin refuse pushes and the step after it.
  `_lym/landing/summary.md`'s Findings says the same.
- F2: the largest load gap within a pair now reads 3.5 in `report.md` and in `_lym/landing/summary.md`.
- F3: `report.md`'s second Findings bullet now names `internal/reedengine` at tier1 (24 percent),
  `internal/loomcli` at tier2 (16 percent) and `internal/landingshed` (11 percent).

The change is documents only, so no test was added or changed and no test gate ran.
`lym loom validate-description` and `lym loom lint-comments` both passed.

## Self-check

No fork returned a finding (fix-code-correctness, fix-consistency, fix-proposal, fix-affected-set).

## Disputed

## Deferred

## Rulings
