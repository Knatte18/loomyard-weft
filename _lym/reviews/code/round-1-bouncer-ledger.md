---
round: 1
ledger:
  - key: missing-capability-skip-covers-one-peer-only
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: gate-farm-doc-omits-new-skip-reasons
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: cost-measure-projected-not-read-from-report
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: uv-skip-reason-not-last-printed-line
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings. One is gating (F1, design MEDIUM): the skip-reason selection covers only the three phrases seen on one peer. F2 asks the farm doc to list the new reasons. F3 is the parent's choice on whether a log-derived projection meets the Measure. F4 notes the uv skip phrase may not be the test's last printed line.
