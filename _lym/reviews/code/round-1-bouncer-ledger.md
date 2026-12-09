---
round: 1
ledger:
  - key: heddle-store-changes-deferred-no-owner
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: help-text-two-render-orders
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: legacy-entry-condition-lost-on-takeover
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: orch-only-workaround-placement-conflict
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so there is no earlier ledger.
F1 maps to `heddle-store-changes-deferred-no-owner`, F2 to `blast-radius-understated`, F3 to `help-text-two-render-orders`,
F4 to `legacy-entry-condition-lost-on-takeover` and F5 to `orch-only-workaround-placement-conflict`.
None is gating: the one design finding is LOW, and the two MEDIUM findings are decision and consistency class.
