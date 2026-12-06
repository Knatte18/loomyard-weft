---
round: 2
ledger:
  - key: endpoint-request-under-account-file-lock
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-danger-door-two-way-should-be-one-way
    rounds: [1]
    status: resolved
  - key: user-reference-omits-self-taken-reading
    rounds: [1]
    status: resolved
  - key: contract-test-tier-choice
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: floored-fractional-reset-loses-merge
    rounds: [1]
    status: resolved
  - key: window-doc-comments-name-only-status-line
    rounds: [1]
    status: resolved
  - key: unrecorded-token-expiry-passes-unchecked
    rounds: [1]
    status: resolved
  - key: both-windows-recording-written-by-hand
    rounds: [2]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: credentials-file-stand-in-written-by-hand
    rounds: [2]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
---

Round 1 raised seven findings; round 2 resolved five of them.
The endpoint-request-under-lock finding narrowed from MEDIUM to LOW: the pre-lock refresh closes the common case, and the remaining race is the ten-minute boundary.
The contract test's tier is still unexplained, and now carries class `design` at MEDIUM.
Round 2 added two BLOCKING stand-in findings: the hand-written `both-windows.json` answer and the hand-written credentials file `loginWithToken` writes.
Both need a ruling or a live run from the run's parent.
