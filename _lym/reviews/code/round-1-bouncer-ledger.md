---
round: 1
ledger:
  - key: reed-bar-farm-idle-state
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: gaterows-test-ended-row-fields
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: header-farm-error-duplicated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farmpanel-test-duplicate-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: open-pane-refusal-empty-run
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised five findings (F1 to F5): two MEDIUM consistency, one LOW design, one LOW consistency, one NIT design. None is gating, so the loop converged. Every fix is a local correction whose result the finding text already fixes.
