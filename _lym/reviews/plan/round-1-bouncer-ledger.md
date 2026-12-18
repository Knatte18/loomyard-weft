---
round: 1
ledger:
  - key: peer-start-tests-fake-farmserve
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: offer-ssh-port-never-recorded-as-sshport
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: machine-start-unit-beside-outside-own-user-server
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: peer-service-unit-restart-loop-on-held-lock
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: docs-still-say-pair-writes-setup-script
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lym-files-background-misses-peers-dir-files
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: new-tests-of-mixed-tiers-name-no-file
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: setup-script-mode-check-dropped
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: write-root-steps-unreachable-noop
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round; all nine findings are open.

- Gating: the farmserve fakes in the tests of cards 10 and 12 (a `PATTERN-test-stand-ins` breach), the unrecorded `SSHPort` across cards 9 and 11, card 12's own-user unit start beside a server running outside the unit, and card 8's peer service unit restarting while another process holds its lock.
- Not gating: two stale docs card 13 does not target, the `PATTERN-lym-files` peers-directory list, test files left unnamed in cards 4 and 8, the dropped 0600 mode check in card 4, and the unreachable no-op in `WriteRootSteps`.
