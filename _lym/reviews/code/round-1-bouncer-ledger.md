---
round: 1
ledger:
  - key: machine-wide-state-grant-overstated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: confined-out-bullet-not-worded-as-obligation
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: exceptions-sentence-points-by-position
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 reviewed a docs-only change to the `PATTERN-lym-files` entry and its background file.
It raised three consistency findings, all in `pattern/PATTERN-lym-files.md`, and each comes with the replacement wording or the exact rewrite.

- `machine-wide-state-grant-overstated` (F1): the text says no grant reaches the per-user state directory, but only a write grant reaching a guarded path refuses the session's start.
- `confined-out-bullet-not-worded-as-obligation` (F2): the general bullet reads as a description and does not name where a new directory of this kind must be added.
- `exceptions-sentence-points-by-position` (F3): a sentence locates the exceptions by count and position.

No design-class or BLOCKING finding was raised, so the loop converged.
