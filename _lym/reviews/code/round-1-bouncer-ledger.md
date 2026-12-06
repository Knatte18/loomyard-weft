---
round: 1
ledger:
  - key: live-checks-dropped-no-covering-test
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: endstrayline-reads-for-test-verb
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: status-tests-three-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: phasetext-duplicates-decidegoing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so there is no earlier ledger.
F1 maps to `live-checks-dropped-no-covering-test`, F2 to `endstrayline-reads-for-test-verb`, F3 to `status-tests-three-narrow` and F4 to `phasetext-duplicates-decidegoing`.
Each fix is spelled out in the finding text, so all four are mechanical.
Nothing gates, so the loop converges.
