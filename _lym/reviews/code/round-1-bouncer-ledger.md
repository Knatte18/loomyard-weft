---
round: 1
ledger:
  - key: restart-mid-second-arbiter-attempt-reads-closed
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: llm-driver-park-writes-no-hand-back
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: failure-hand-back-empty-reason
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: batten-hold-ignores-hand-back
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: run-stopped-notice-reason-untested
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: batten-closed-wiring-untested
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: summary-omits-unrun-file-length-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: sheddriver-docs-omit-arbiter-attempt
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: test-call-rerun-stale-comment
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised ten findings and approved the diff with none BLOCKING.
The fix for the stale stop question holds on the Go driver's main path.
Two MEDIUM paths to the same stale verdict remain: a driver restart during a second arbiter attempt, and the llm driver's park, which writes no hand-back record.
The rest are a failure notice with an empty reason, batten's notice hold, two test gaps, two points in the change description and two stale texts.
