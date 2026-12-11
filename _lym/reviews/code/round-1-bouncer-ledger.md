---
round: 1
ledger:
  - key: merge-danger-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding (F1).
The change description names `parentlock` as the blast radius, while `ProcessAlive` also judges records in other packages, including the landing queue.
The finding text fixes the exact replacement line, so the correction is mechanical.
No design-class or BLOCKING finding was raised.
