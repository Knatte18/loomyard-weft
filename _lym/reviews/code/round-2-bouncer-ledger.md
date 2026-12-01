---
round: 2
ledger:
  - key: engine-tests-deleted-without-core-row
    rounds: [1]
    status: resolved
  - key: prime-code-refusal-reads-branch-for-owed-only
    rounds: [1]
    status: resolved
  - key: goal-not-reached-rules-remain-in-engine
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: loosened-assertions-no-trailer
    rounds: [1]
    status: resolved
  - key: board-write-file-written-assertion-lost
    rounds: [1]
    status: resolved
  - key: stale-pull-reflog-test-doc
    rounds: [1]
    status: resolved
  - key: stale-junction-pattern-header
    rounds: [1]
    status: resolved
  - key: engine-delegates-of-moved-rules
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: identity-function-as-core-rule
    rounds: [1]
    status: resolved
  - key: summary-line-counts-off
    rounds: [1]
    status: resolved
---
Round 2 resolved eight of round 1's ten keys.
Two stay open.
`goal-not-reached-rules-remain-in-engine` (round 2 F1) is the parent's ruling on accepting the partial move.
`engine-delegates-of-moved-rules` (round 2 F2) is down to the one `DeriveWarpName` delegate in `clone.go`.
