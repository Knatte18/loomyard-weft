---
round: 1
ledger:
  - key: quiet-key-takes-account-average-rate
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: exhausted-seven-day-window-admits
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: summary-merge-door-called-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: retired-pacing-target-not-warned
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-tests-names-one-moved-total
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.
The gating item is the fallback rate for a key that met the minimum active time with no rise:
it takes the account's average, which includes rise from times the key was not active.
The seven-day item is a choice for the run's parent: accept that a reached weekly limit admits, or refuse on it.
The remaining items are a missing warning for the retired `claude.pacing.target` and two corrections to the change description.
