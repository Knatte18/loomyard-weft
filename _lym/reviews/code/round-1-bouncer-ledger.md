---
round: 1
ledger:
  - key: overview-mixed-group-kind-from-first-target
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised one LOW design finding, F1: `overviewPlace.object` reads a mixed text and JSON-object group's kind from `targets[0]` alone.
The review's fix text fixes the result, so the fix is mechanical.
It is not gating, so the loop converges.
