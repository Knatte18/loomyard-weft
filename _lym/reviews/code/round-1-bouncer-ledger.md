---
round: 1
ledger:
  - key: describe-clean-gate-findings-say-commit
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: describe-undoes-leftover-edit-instead-of-committing
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: describe-gate-order-test-duplicates-darn-verify-budget
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, with no earlier ledger.
F1 maps to the first key and gates the loop.
F2 is a parent ruling and F3 a mechanical test move.
