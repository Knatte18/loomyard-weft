---
round: 1
ledger:
  - key: two-arg-run-counted-as-subtest
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: moved-package-fails-test-count
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: other-task-rise-lifts-count
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: verify-stop-texts-omit-test-count
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: count-rise-drops-cost-baselines
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: budget-doc-comments-time-or-cost-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-raise-cost-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: bug-entry-fragment-count-unconditional
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, with eight findings, all open.
Three concern how the test count is judged: what counts as a subtest, which merge-base count a moved package is held to, and whose rise lifts a finding.
One leaves a choice to the author: whether a test-count rise should also drop the package's cost baselines.
The other four are texts that do not match the new third kind of budget finding or its condition.
