---
round: 1
ledger:
  - key: batch-wait-recorded-without-waiting
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: pair-branch-tip-wait-read-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: no-review-row-run-wait-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: undecodable-wait-record-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-lock-wait-stretch-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: batch-wait-min-doc-misses-review-row-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reportengine-allowlist-widening-no-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings, all open in this ledger.
The two that gate are a production defect, a batch wait recorded when `gatherBatch` never slept,
and a coverage gap on the landing wait record read at a pair branch's tip.
The rest are coverage gaps, one field doc and one missing `Loosened-Check:` trailer.
