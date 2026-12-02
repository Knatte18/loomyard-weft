---
round: 1
ledger:
  - key: gate-hold-check-then-act
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: arbiter-hold-refusal-assumes-driver
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: arbiter-deadline-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-gate-hold-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: geometry-error-misreports-arbiter
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger exists.
F1 is the only gating finding: the gate-hold check should move into the verified send path, right before the paste.
F2 through F6 are local corrections whose text the findings already fix.
