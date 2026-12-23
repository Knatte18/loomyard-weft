---
round: 1
ledger:
  - key: unproven-key-or-name-takes-over-peer
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: signer-peer-service-stays-on-old-build
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: swap-back-has-no-earlier-release
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: release-share-retakes-failed-release
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: fallback-install-cuts-active-runs
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: service-restart-waits-on-standing-connection
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-policy-other-peers-undefined
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: join-name-has-no-key-to-bind
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: wsl-farm-withholds-release-key
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: status-feed-does-not-fit-logon-task
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: send-only-wsl-made-a-farm
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: ssh-far-side-command-unguarded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: derived-role-follows-peer-list
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: first-join-on-old-record-undefined
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: blocked-sender-on-wsl-farm-not-told
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: ssh-only-farm-user-keeps-old-server
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: slack-trust-lost-on-linking
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: board-order-not-held
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: ssh-peer-key-line-on-rename-block-forget
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: later-join-flags-and-emptied-lists
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stored-pairings-still-dialled
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: config-unset-names-no-layer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: swap-refusal-inside-unit-unseen
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: hibernation-writes-ram-root
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: swap-figure-misses-changed-path
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: peer-join-text-farm-key-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: 26 findings (3 BLOCKING, 15 MEDIUM, 8 LOW), keys in the order of F1 to F26. Verdict `CONTINUE`.

The review says the design answers the board entry, but three mechanisms do not work as written: what a tailnet address proves, the upgrade of the machine that signs releases, and the farm's swap back.
The other MEDIUM findings cluster around release delivery and restarts, first-join and upgrade states, the WSL farm and the SSH link.

`board-order-not-held` is for the run's parent only.

`peer-join-text-farm-key-rule` may rest on older text: the declared `PATTERN-peer-join` text given to this round already keeps the `AuthorizedKeysCommand` clause.
