---
round: 1
ledger:
  - key: midmerge-row-dropped
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: failed-carry-stale-stamp-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: unpushed-hubwide-commit-test-removed
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: tier1-target-missed
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: removed-assertions-no-loosened-check
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: merged-hold-log-unread-fact
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised six findings, none recurring.
Three are gating design findings from removed tests: the mid-merge prime row, the failed run_settings carry walk, and the unpushed hub-wide commit test.
The tier1 time target miss is a decision for the parent.
The removed assertions without a `Loosened-Check:` trailer and the mid-merge log value are minor.
