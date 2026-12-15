---
round: 2
ledger:
    - key: shared-farm-user-no-peer-identity
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d3-carryover-breaks-both-sides-approval
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: own-user-operator-files-readable
      rounds:
        - 1
      status: resolved
    - key: own-user-no-ram-root
      rounds:
        - 1
      status: resolved
    - key: revoke-removes-forced-line-wrong-machine
      rounds:
        - 1
      status: resolved
    - key: offer-token-lacks-serving-mode
      rounds:
        - 1
      status: resolved
    - key: relay-checks-wrong-approval
      rounds:
        - 1
      status: resolved
    - key: one-relay-session-per-sender
      rounds:
        - 1
      status: resolved
    - key: no-step-authorizes-peer-key-farm-user
      rounds:
        - 1
      status: resolved
    - key: tent-refusal-bounds-nothing-untented
      rounds:
        - 1
      status: resolved
    - key: keep-off-run-wait-or-fail
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: forced-command-restrictions-unpinned
      rounds:
        - 1
      status: resolved
    - key: peer-link-outside-sshd-unbounded
      rounds:
        - 1
      status: resolved
    - key: osl46-userns-settings-unchecked
      rounds:
        - 1
      status: resolved
    - key: start-probe-should-be-real-namespace-start
      rounds:
        - 1
      status: resolved
    - key: policy-file-owner-mode-unstated
      rounds:
        - 1
      status: resolved
    - key: install-lock-new-update-frame-unanswered
      rounds:
        - 1
      status: resolved
    - key: operator-lym-gets-no-release
      rounds:
        - 1
      status: resolved
    - key: rationale-restates-rejected-alternatives
      rounds:
        - 1
      status: resolved
    - key: forced-command-replaces-sender-sessions
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: own-user-no-install-toolchain-status-dirs
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: keep-off-does-not-bind-peer-runs
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 19 findings. Round 2 resolved 16 of them. Three round-1 keys stay open: F1 (shared-farm-user-no-peer-identity) and F2 (d3-carryover-breaks-both-sides-approval) still carry BLOCKING design findings, and F11 (keep-off-run-wait-or-fail) is open as the MEDIUM F6. Round 2 adds three new BLOCKING design keys: the forced command replaces the sender's start, forward and package-probe sessions (F3); own-user mode names no install directory, toolchain parent or status directory (F4); and keep-off does not bind a peer's runs (F5).
