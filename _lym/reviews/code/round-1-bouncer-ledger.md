---
round: 1
ledger:
  - key: tackler-test-empty-path-rendering-unchecked
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: one finding (F1). In `TestTacklerCall_SpawnPath` the row with no log paths, and the older report row, do not check that an absent path renders as `none`. The review names the replacement assertion. No gating finding; converged.
