---
round: 1
ledger:
  - key: lymtemp-production-remove-out-of-scope
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: timing-figures-no-path-sign
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised two non-gating findings.
F1 asks to revert the production `lymtemp` removal change and open read-only directories in the test kit instead.
F2 is for the run's parent: the timing figures carry no sign that the after run reached the shared caches.
