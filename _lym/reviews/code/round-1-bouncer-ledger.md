---
round: 1
ledger:
    - key: configreg-machine-key-test-stale
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: farm-after-redial-test-handwrites-state
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: farm-dial-timeout-exceeds-redial-grace
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: farm-tier-parallel-hub-side-not-farm-side
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: place-tier-redial-retry-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: summary-merge-danger-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: place-tier-no-retry-when-farm-already-back
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farm-after-redial-wall-clock
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: local-wait-moves-to-disconnected-farm
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farm-tier-parallel-undeclared-tier-silent
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised ten findings, all still open: F1 to F10 in the review's order.
F1 and F2 are BLOCKING; F3, F5 are design MEDIUM; F4 is a decision for the run's parent; F6 is a change-description fix.
