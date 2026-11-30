---
round: 1
ledger:
  - key: summary-shortest-prefix-claim-false
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-misattributes-constant-deletion
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 reviewed an empty commit range, so the change description was the subject.
Both open findings are claims in `_lym/landing/summary.md`:
that the `gatedNoGateStep` match is the shortest distinguishing prefix (F1),
and that `41c7557e0` deleted the `gatedReportedFailureRun` and `gatedReportedFailureAsk` constants (F2).
Neither is gating.
