---
round: 1
ledger:
  - key: removed-assertions-no-loosened-check
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: overview-steps-pass-without-walk-commit
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: ensureorwarn-test-duplicates-held-lock-fixture
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-names-other-work
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, one MEDIUM and three LOW.
The MEDIUM is the removed assertions that no trailer or sibling test accounts for.
Each fix is spelled out in the finding text, so all four are mechanical.
