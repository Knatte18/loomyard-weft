---
round: 1
ledger:
  - key: hub-gate-yaml-farm-false-not-set
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised one finding, F1: the hub's `farm: false` on tier0 and tier1 is built by no change.
It is a decision-class deferral to the parent, not a code defect.
The ledger carries it open; it does not gate.
