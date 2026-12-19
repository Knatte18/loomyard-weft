---
round: 1
ledger:
  - key: summary-figures-pool-pre-hold-reexecs
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-hold-lengths-and-minute-sooner-claims-overstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings, both in `_lym/landing/summary.md`.

- `summary-figures-pool-pre-hold-reexecs` (F1): the measurement behind the four-minute bound includes 75 re-execs from before the hold existed. The review reports that the choice still holds on the 23 under the hold.
- `summary-hold-lengths-and-minute-sooner-claims-overstated` (F2): landing-to-re-exec times are read as hold lengths with too small an offset, and the gain over a five-minute bound is overstated.
