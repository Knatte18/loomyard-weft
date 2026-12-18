---
round: 1
ledger:
  - key: summary-describes-prefix-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-two-way-on-config-meaning-change
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: idle-orch-goal-point-unbuilt
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: hub-layout-duplicated-in-claudeengine
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings and no BLOCKING one. None is gating. F1 and F2 are corrections to the change description. F3 needs a ruling from the parent on whether the existing `activeSpan` covers idle orchs. F4 moves the hub-layout inverse into `fabriclayout`.
