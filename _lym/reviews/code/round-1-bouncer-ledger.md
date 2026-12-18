---
round: 1
ledger:
  - key: kernel-counts-doc-claims-load-steady
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: test-isolation-background-overstates-reaping
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: second-proc-stat-state-parser
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three LOW consistency findings. F1 maps to kernel-counts-doc-claims-load-steady, F2 to test-isolation-background-overstates-reaping, and F3 to second-proc-stat-state-parser. Each has a local fix the review text already spells out. No finding is gating.
