---
round: 4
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
        - 4
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: summary-describes-deleted-both-windows-recording
      rounds:
        - 4
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised seven findings; rounds 2 and 3 resolved all but the stand-in findings.
Round 4 resolves `both-windows-recording-written-by-hand`: the hand-written recording is deleted and the one left is live-sourced.
The credentials-file key stays open, now `design` since the parent ruled it in scope.
Its fix is fully specified: a shape check in `TestUsageEndpoint_Contract` that fails on drift, plus a doc sentence on `loginWithToken`.
The deletion also left `_lym/landing/summary.md` describing the removed recording, a new consistency key with a fixed two-line replacement.
