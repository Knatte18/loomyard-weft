---
round: 1
ledger:
  - key: endpoint-request-under-account-file-lock
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-two-way-should-be-one-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: user-reference-omits-self-taken-reading
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: contract-test-tier-choice
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: floored-fractional-reset-loses-merge
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: window-doc-comments-name-only-status-line
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unrecorded-token-expiry-passes-unchecked
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised seven findings, none recurring.
The one gating finding is the endpoint request running inside the hub account file's lock on the auto-row settling path.
The tier of the contract test is a ruling for the run's parent.
The rest are local corrections to the change description, the user reference, doc comments and the reset rounding.
