---
round: 1
ledger:
  - key: scan-reset-checks-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: added-scan-behaviors-uncovered
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: scan-head-read-after-decode
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: readstring-rationale-on-wrapper
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-understates-unchanged-check-cost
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

Round 1 opens the record.
The one gating item is test coverage of the incremental transcript scan's restart checks (different file, shorter file, changed head).
The other items are uncovered scan behaviors, a race window between decoding and reading the kept head,
a doc paragraph left on the wrong function, and two claims in the change description.
