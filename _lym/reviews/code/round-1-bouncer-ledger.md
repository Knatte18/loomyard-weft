---
round: 1
ledger:
  - key: summed-test-time-before-side-misstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-slow-steps-under-1s-overstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: step-flow-figures-not-recomputable-from-calls-data
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gap-figures-rounded-from-table
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised four consistency findings on the accuracy and traceability of the study's figures.
None is gating, so the loop converged.
