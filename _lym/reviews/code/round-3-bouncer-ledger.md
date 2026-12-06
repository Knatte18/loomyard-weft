---
round: 3
ledger:
    - key: endpoint-request-under-account-file-lock
      rounds:
        - 1
        - 2
        - 3
      status: resolved
    - key: merge-danger-door-two-way-should-be-one-way
      rounds:
        - 1
      status: resolved
    - key: user-reference-omits-self-taken-reading
      rounds:
        - 1
      status: resolved
    - key: contract-test-tier-choice
      rounds:
        - 1
        - 2
        - 3
      status: resolved
    - key: floored-fractional-reset-loses-merge
      rounds:
        - 1
      status: resolved
    - key: window-doc-comments-name-only-status-line
      rounds:
        - 1
      status: resolved
    - key: unrecorded-token-expiry-passes-unchecked
      rounds:
        - 1
      status: resolved
    - key: both-windows-recording-written-by-hand
      rounds:
        - 2
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: credentials-file-stand-in-written-by-hand
      rounds:
        - 2
        - 3
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised seven findings and round 2 resolved five of them.
Round 3 resolves the last two round 1 keys: the lock claim now holds, since no request runs under either lock, and the contract test's tier comment gives its reason.
Two BLOCKING stand-in findings remain from round 2.
The hand-written `both-windows.json` recording is still in place and is the circling key.
The hand-written credentials file awaits the parent's ruling: accept the gap, or hold its shape in the contract test.
