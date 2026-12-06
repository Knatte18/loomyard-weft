---
round: 1
ledger:
  - key: junit-recordings-hand-edited-path
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: farm-roundtrip-test-never-passed
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: managed-python-skip-misnames-uv-failure
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-closure-empty-records-panic
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round and has no earlier ledger.
F1 (`junit-recordings-hand-edited-path`) is the gating finding: two recordings must be re-recorded from a real pytest run.
F2 (`farm-roundtrip-test-never-passed`) is deferred to the run's parent.
F3 and F4 are local test-code corrections the review text already fixes.
