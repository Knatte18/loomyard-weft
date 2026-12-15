---
round: 3
ledger:
    - key: shared-farm-user-no-peer-identity
      rounds:
        - 1
        - 2
      status: resolved
    - key: d3-carryover-breaks-both-sides-approval
      rounds:
        - 1
        - 2
      status: resolved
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
      status: resolved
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
    - key: own-user-no-install-toolchain-status-dirs
      rounds:
        - 2
      status: resolved
    - key: keep-off-does-not-bind-peer-runs
      rounds:
        - 2
      status: resolved
    - key: permitlisten-host-mismatch-sender-forward
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: policy-file-lacks-port-and-kept-off-facts
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 19 findings and round 2 resolved 16 of them. Round 2 left three keys open and added three more. Round 3 resolves all of those. The review's prior answers show F1 to F6 settled, and keep-off is resolved except for the policy-file source that F8 names.

Two new BLOCKING design keys remain. The permitlisten value `localhost:<port>` does not match the sender's `127.0.0.1` forward, which would refuse every pinned-port forward. The policy file does not hold the pinned ports and kept-off rows that the farm user's entry and server need, because the farm user cannot read the D1 record.
