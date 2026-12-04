---
round: 1
ledger:
  - key: probe-failure-counts-as-repeat
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: bisection-probe-no-flow-test
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: probe-runs-package-whole
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: doc-whole-verify-never-twice
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gate-slot-background-stale-rerun
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: probe-test-repins-parsing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

First round, no earlier ledger.
F1 is the one gating finding of design weight: a failed probe must count as a repeat only when its report names a probed test.
F2 asks for a flow subtest of the bisection probe.
F3 to F6 are local corrections: probe named tests only, a narrower doc clause, a stale background line, and a leaner probe test.
