---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The acceptance that internal/creelcli runs within its 60 s tier2 budget is still not shown, because the host never quietened. On the branch tip (afd9d64e8) the package took 135.5 s, and 84.9 s when re-run alone, with other work keeping 99% of CPU time busy, so neither figure is valid; load stayed above 5 for a further 30 minutes. To close: the parent or operator runs `lym gate test ./internal/creelcli --tier 2` on a host with no other gate work. Within 60 s, the change description's To-check-by-hand line gets the flow and package times; over it, the flow in internal/creelcli/smoke_broker_test.go needs a further cut."
  - id: F2
    disposition: fixed
---

## Changes

- F2: dropped the `brokerKeepWarmCap` bullet under `## To check by hand` in `_lym/landing/summary.md`.
  The Design decisions section already states the recorded margin, so nothing was left to check by hand.
- F1 (deferred): the same file's line now says the package was not timed on a quiet host after the last cut, since it has since been timed under load.
- `lym loom validate-description` passed after the last edit.
- No code or test changed, so there is no commit and no red-check.

Figures from the loaded runs (log `20261216T154609Z-tier2-3275258.log`), all 171 run tests passed, 2 skipped:

| Run | Package | Flow | `AConflictIsStagedAndContinued` |
|---|---|---|---|
| First | 135.5 s | 125.5 s | 10.5 s |
| Re-run alone | 84.9 s | 73.7 s | 17.5 s |

The conflict step's time swings between the two runs and was not the larger step in the first, so no cut was made on these figures.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

- F1: see the `reason` above.

## Rulings
