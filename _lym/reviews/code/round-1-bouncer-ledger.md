---
round: 1
ledger:
  - key: upkeep-test-farm-tests-unaddressed
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: stale-host-override-statements
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: board-tidy-stencil-skip-line-rerun
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: kept-tool-skips-wider-than-accepted
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: farm-doc-overstates-upkeep-local-runs
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-unsupported-test-farm-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-merge-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 found no defect in the changed code's correctness or tests.
The open items are the board entry's second point (upkeep tests that start a test farm), statements of the old placement rule,
the board-tidy step's missing rule for the skip line, the reach of the kept skips, and claims in the change description.
The test-farm tests and the reach of the kept skips each need the parent's choice.
