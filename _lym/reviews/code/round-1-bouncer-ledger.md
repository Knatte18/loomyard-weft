---
round: 1
ledger:
  - key: takeBatch-cancel-error-dropped
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: one-member-left-out-landing-test-gap
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: summary-overstates-coverage-gap
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gate-verdict-rows-test-other-package-predicate
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: newChainBisection-garbled-comment
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five LOW findings, F1 to F5, in the order of the ledger above.
None gates, so the loop converges at round 1.
