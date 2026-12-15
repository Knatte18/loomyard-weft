---
round: 1
ledger:
  - key: farm-lacking-warning-stale-machine
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding, F1, mapped to `farm-lacking-warning-stale-machine`. The lacking-package warning does not compare the notice's SSH destination with the hub's current farm destination, so it can name a machine the hub no longer uses. The review's fix text names the exact change, so it is mechanical. It is LOW, so it does not gate.
