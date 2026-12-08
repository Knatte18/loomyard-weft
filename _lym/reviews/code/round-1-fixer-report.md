---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The row gives account 1 a five-hour use of 97, not the proposed 60: at 60 the row still passed with an expired reading counted as current, since the passed reset floors the horizon to a minute and inflates the room score."
  - id: F5
    disposition: fixed
---

## Changes

- F2: `_lym/landing/summary.md` now says `**Door:** one-way`, and `## Design decisions` says a tuned `claude.pacing.weights` value gives a different balance.
  No ruling on F1 reached this round; if the parent takes F1's choice (a), this goes back to two-way with the reason named there.
  `lym loom validate-description` passes.
- F3: `windowRoomScore` takes the pacing horizon as at most the five-hour window's length.
  Its comment, `doc.go`, `template.yaml`, `docs/reference/claude-accounts.md` and the description say so.
  No test added, since the finding is no coverage gap.
- F4: added the `TestOrderCandidates` row `AnAccountWhoseFiveHourResetPassedWithLessWeeklyUseRanksFirst`, and named it in the description.
  Red-checked in tier 0 with `forecast.go` counting an expired reading as current (`case read:`):
  it failed with `[2 1], refused [1]; want [1 2], refused []`.
- F5: `docs/overview.md` says each factor scores about 1 at its even reference.

The `claudeengine` package passes in tier 0.

## Self-check

- fix-code-correctness, LOW, the expired-reading row passes with the stale reading counted as current: fixed (use raised to 97).
- fix-consistency, MEDIUM, "an unused window scores 1" stated without its condition in `doc.go`, `template.yaml` and `claude-accounts.md`: fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
