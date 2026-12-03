---
round: 1
ledger:
  - key: own-origin-read-ambiguous-other-prefix
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: removal-probe-skips-remote-read
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: budget-exempt-row-not-reported
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: timings-method-and-pairteardown-slowdown
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: no-into-clone-narrow-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first review; there is no earlier ledger.
Two gating design findings are open: the own-origin read fails on an ambiguous other-prefix listing (F1), and the removal probe skips the remote read (F2).
Two decision findings (F3, F4) belong to the run's parent.
The merge-danger door (F5) and the narrow clone test (F6) are LOW consistency items.
