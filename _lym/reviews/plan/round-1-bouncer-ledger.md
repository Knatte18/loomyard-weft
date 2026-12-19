---
round: 1
ledger:
  - key: decidehalf-forkmismatch-arms
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: redfirst-verify-arrow-and-final-target
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: redfirstrun-exit5-row
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: settledecisioncontinue-left-inline
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: shedverbs-loop-go-line-budget
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: ratchet-files-assumed-to-shrink
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: waiterflow-backoff-rows-destination
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: redfirst-tier0-test-file-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: leavestodriver-nil-check
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reroute-file-comment-untargeted
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---
Round 1 opened ten keys, and none is resolved yet.
The review reports that the plan carries every Decision of the record and that the cards' claims about the code hold almost everywhere it read them.
The gaps are of three kinds:

- arm lists, rows or targets missing from staged functions (decideHalf, red-first, waiter flow, LeavesToDriver, reroute.go);
- one rule left inline under an exemption the decision record does not give (settleDecisionContinue);
- files near or over the length cap with no line budget (loop.go, drive.go, bouncer.go).
