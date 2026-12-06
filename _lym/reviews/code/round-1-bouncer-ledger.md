---
round: 1
ledger:
  - key: pairteardown-three-live-rigs
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: blast-radius-omits-production-code
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings.
F1 asks the parent to choose between three live rigs and one shared rig for the pairteardown tier2 split.
F2 asks for the change description's blast radius to read `board` instead of `tests`.
Neither gates, so the loop converged in round 1.
