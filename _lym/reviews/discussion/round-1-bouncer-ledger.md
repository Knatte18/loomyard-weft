---
round: 1
ledger:
  - key: module-test-counterparts-vs-pattern-test-entries
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: discovered-offer-lacks-ssh-destination
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: authorized-keys-command-user-and-bound
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: revoke-frees-ports-on-older-root-step
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: policy-holds-no-key-and-setup-revision-still-rises
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: discovery-port-reaches-lan-and-other-users
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: pending-offer-collision-flood-and-pairing-code
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: offer-expiry-removes-live-peer-key
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: strand-bound-vs-first-peer-start
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: fresh-wsl-farm-records-own-user-mode
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unit-restart-policy-vs-drain
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: tool-facts-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: test-stand-ins-text-vs-job-stand-in
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: creel-machine-mail-on-peer-links
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: later-package-needs-second-root-step
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: root-owned-policy-directory-premise
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: module-versions-clause-contradiction
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: design-wrong
  - key: offer-without-release-key
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round: 18 findings, all open.

- **Module boundary and tests:** the test counterparts, the job stand-in's declared PATTERN text and the module version pinning.
- **Farm access and root steps:** the keys command, revoke on an older root step, the policy as key source and the policy directory premise.
- **Start and discovery:** the SSH destination, the listener's reach, pending offers and their keys, the first run of `lym peer start`, the unit restart policy and unpinned tool facts.
- **Open for the parent:** creel's machine mail, and the further root step for a later package.
