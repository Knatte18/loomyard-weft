---
round: 1
ledger:
  - key: halted-review-batten-record-outlives-teardown
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: pattern-pair-remote-leftover-list-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: resume-races-halted-review-teardown
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: request-landed-contract-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: runview-lacks-subject-gone-fact
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 raised five findings. The gating one is that tearDownLeftover discards pairteardown.Result, so a halted review's batten run record, and its Warning, outlive the torn-down pair. The rest are a stale pair-remote pattern background, a resume race that needs RefuseWhenBusy, a stale Request.Landed contract, and the departure from the Goal's run-view fact, which the run's parent must rule on.
