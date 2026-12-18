---
round: 1
ledger:
  - key: hold-text-live-trim-clause-all-reasons
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: queuereport-hold-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lru-doc-overclaims-recheck
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-not-run-claim-false
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five LOW consistency findings (F1 to F5), each with a concrete wording fix. None is gating, so the loop converges.
