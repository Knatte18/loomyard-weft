---
round: 1
ledger:
  - key: spawn-test-lowers-shared-core-limit
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: rerun-records-double-call-counts
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: spawn-test-rows-pass-on-others-limit
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: calls-doc-drops-hub-qualifier
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: package-doc-omits-hard-limit-zero
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised its findings in two areas of `internal/gatecli`: the core-limit spawn test with its package doc, and the per-call test counts of the gate report.
The two MEDIUM design findings gate the round.
