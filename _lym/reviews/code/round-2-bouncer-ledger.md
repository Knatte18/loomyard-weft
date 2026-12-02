---
round: 2
ledger:
  - key: configreg-machine-key-test-stale
    rounds: [1]
    status: resolved
  - key: farm-after-redial-test-handwrites-state
    rounds: [1]
    status: resolved
  - key: farm-dial-timeout-exceeds-redial-grace
    rounds: [1]
    status: resolved
  - key: farm-tier-parallel-hub-side-not-farm-side
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: place-tier-redial-retry-untested
    rounds: [1]
    status: resolved
  - key: summary-merge-danger-understated
    rounds: [1]
    status: resolved
  - key: place-tier-no-retry-when-farm-already-back
    rounds: [1]
    status: resolved
  - key: farm-after-redial-wall-clock
    rounds: [1]
    status: resolved
  - key: local-wait-moves-to-disconnected-farm
    rounds: [1]
    status: resolved
  - key: farm-tier-parallel-undeclared-tier-silent
    rounds: [1]
    status: resolved
---
Round 1 raised ten findings, F1 to F10.
Round 2 resolved nine of them; the review's prior answers name the fix for each.
The tenth, F4 as `farm-tier-parallel-hub-side-not-farm-side`, returned as F11: a decision class MEDIUM held for the run's parent.
