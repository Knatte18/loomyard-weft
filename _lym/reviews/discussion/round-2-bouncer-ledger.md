---
round: 2
ledger:
    - key: unproven-key-or-name-takes-over-peer
      rounds:
        - 1
      status: resolved
    - key: signer-peer-service-stays-on-old-build
      rounds:
        - 1
      status: resolved
    - key: swap-back-has-no-earlier-release
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: release-share-retakes-failed-release
      rounds:
        - 1
      status: resolved
    - key: fallback-install-cuts-active-runs
      rounds:
        - 1
      status: resolved
    - key: service-restart-waits-on-standing-connection
      rounds:
        - 1
      status: resolved
    - key: farm-policy-other-peers-undefined
      rounds:
        - 1
      status: resolved
    - key: join-name-has-no-key-to-bind
      rounds:
        - 1
      status: resolved
    - key: wsl-farm-withholds-release-key
      rounds:
        - 1
      status: resolved
    - key: status-feed-does-not-fit-logon-task
      rounds:
        - 1
      status: resolved
    - key: send-only-wsl-made-a-farm
      rounds:
        - 1
      status: resolved
    - key: ssh-far-side-command-unguarded
      rounds:
        - 1
      status: resolved
    - key: derived-role-follows-peer-list
      rounds:
        - 1
      status: resolved
    - key: first-join-on-old-record-undefined
      rounds:
        - 1
      status: resolved
    - key: blocked-sender-on-wsl-farm-not-told
      rounds:
        - 1
      status: resolved
    - key: ssh-only-farm-user-keeps-old-server
      rounds:
        - 1
      status: resolved
    - key: slack-trust-lost-on-linking
      rounds:
        - 1
      status: resolved
    - key: board-order-not-held
      rounds:
        - 1
      status: resolved
    - key: ssh-peer-key-line-on-rename-block-forget
      rounds:
        - 1
      status: resolved
    - key: later-join-flags-and-emptied-lists
      rounds:
        - 1
      status: resolved
    - key: stored-pairings-still-dialled
      rounds:
        - 1
      status: resolved
    - key: config-unset-names-no-layer
      rounds:
        - 1
      status: resolved
    - key: swap-refusal-inside-unit-unseen
      rounds:
        - 1
      status: resolved
    - key: hibernation-writes-ram-root
      rounds:
        - 1
      status: resolved
    - key: swap-figure-misses-changed-path
      rounds:
        - 1
      status: resolved
    - key: peer-join-text-farm-key-rule
      rounds:
        - 1
      status: resolved
    - key: key-proof-can-be-relayed
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: other-installers-leave-peer-service-on-old-build
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1: 26 findings (3 BLOCKING, 15 MEDIUM, 8 LOW). Verdict `CONTINUE`.

Round 2: 3 findings (2 BLOCKING, 1 MEDIUM), all `design`. Verdict `CONTINUE`.
25 of the round 1 keys are resolved.

Still open:

- `swap-back-has-no-earlier-release`: D7 now keeps a copy, but the copy can be one the farm user's login refuses or one that never served.
- `key-proof-can-be-relayed`: new in the text that fixed `unproven-key-or-name-takes-over-peer`. The signature is not tied to the connection it is sent on.
- `other-installers-leave-peer-service-on-old-build`: the restart in D15 misses two of the callers that install a release. It is close to `signer-peer-service-stays-on-old-build`, with different installers.
