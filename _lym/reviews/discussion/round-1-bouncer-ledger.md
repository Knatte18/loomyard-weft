---
round: 1
ledger:
  - key: shared-farm-user-no-peer-identity
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d3-carryover-breaks-both-sides-approval
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: own-user-operator-files-readable
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: own-user-no-ram-root
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: revoke-removes-forced-line-wrong-machine
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: offer-token-lacks-serving-mode
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: relay-checks-wrong-approval
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: one-relay-session-per-sender
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: no-step-authorizes-peer-key-farm-user
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: tent-refusal-bounds-nothing-untented
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: keep-off-run-wait-or-fail
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: forced-command-restrictions-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: peer-link-outside-sshd-unbounded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: osl46-userns-settings-unchecked
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: start-probe-should-be-real-namespace-start
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: policy-file-owner-mode-unstated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: install-lock-new-update-frame-unanswered
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: operator-lym-gets-no-release
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: rationale-restates-rejected-alternatives
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (first round, no prior ledger): 19 findings, 3 BLOCKING (F1 to F3), 11 MEDIUM, 5 LOW. The keys map to F1 through F19 in order. The core problems are the shared farm user's lack of per-peer identity, the D3 carry-over against the both-sides approval rule, and own-user mode's reach beyond the home mask. F14 is a decision for the run's parent.
