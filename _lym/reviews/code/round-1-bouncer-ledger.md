---
round: 1
ledger:
  - key: rename-mixed-coverage-reported
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding.
In `ScopeGuard`, a renamed symbol is still reported when one side is covered by its file and the other by a self glyph.
The scope finding is informational, so the cost is a false deviation in the batch record.
