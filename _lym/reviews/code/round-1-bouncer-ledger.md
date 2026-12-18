---
round: 1
ledger:
  - key: summary-anchored-push-row-count
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: broadrig-header-overclaims-template
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: F1 (summary names twelve anchored-push rows, the table holds thirteen) and F2 (the rig header claims pairs come from a template, but tests still add pairs through `addBroadPair`). Both are local wording fixes whose text the review gives. The loop converges.
