---
round: 1
ledger:
  - key: tier2-flag-withheld-against-decision
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: run7-load-beside-misreported
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: tier1-gain-setup-differences-unnamed
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: run2-overlap-overstated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tier2-package-count-misstated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-failure-beside-run-unevidenced
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: research-index-missing-report
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened every key above.

The blocking one is the outcome for tier2: all measured calls passed, yet the flag was applied to tier1 only,
on a ground the review says the decision record does not give.
Its fix reverses that choice, and the report, the change description and the live gate config follow from it.

The other keys concern the accuracy of the report: load beside runs, the basis of the tier1 comparison,
the tier2 package count, the evidence for runs beside the measured ones, and the research index line.
