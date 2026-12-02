---
round: 1
ledger:
  - key: weaver-waiting-status-not-recorded
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: overview-pane-doc-omits-batch-lines
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: beam-status-help-omits-batch-lines
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three LOW findings: F1 (Weaver never records the waiting status), F2 (overview doc omits the batch lines) and F3 (`lym beam status` help omits them).
Each carries a fix text that fixes the result, so all three are mechanical.
There is no earlier ledger.
