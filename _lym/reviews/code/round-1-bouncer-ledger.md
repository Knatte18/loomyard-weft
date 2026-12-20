---
round: 1
ledger:
  - key: failure-row-restore-not-verified
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: file-header-overclaims-flow-coverage
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised two non-gating findings.

- `failure-row-restore-not-verified` (F1): no failure-row step in `TestHub` confirms its restore returned the shared hub to healthy. The choice is the run's parent's: accept the gap, or add a resolved-check after each restore, which changes the measured figures and needs a ruling on another farm call.
- `file-header-overclaims-flow-coverage` (F2): the header of `internal/preflight/preflight_integration_test.go` says the one flow checks every scenario, though some run in other tests.
