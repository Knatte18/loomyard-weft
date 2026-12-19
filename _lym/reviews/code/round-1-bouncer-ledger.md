---
round: 1
ledger:
  - key: peer-grant-steer-overstates-guard
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: slots-figures-from-unlocked-read
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: slots-only-way-forward-negatives-untested
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: slots-refusal-conditions-undocumented
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 reported that the diff does what the board entry asks, with five minor findings and none gating.
They cover the peer-grant steer text, the unlocked read behind the reported previous cap, missing negative tests, the blast radius line and incomplete documented conditions.
All are local corrections.
