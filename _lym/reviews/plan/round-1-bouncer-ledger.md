---
round: 1
ledger:
  - key: dropin-streamlocal-forwarding-open
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: farmpair-server-outside-lymbin
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: root-follows-farm-user-plants
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: narrowed-approval-frees-port
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: entryfailure-old-lym-wrong-way
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: given-up-forward-drains-listener
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: greet-loopback-port-zero
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: relay-listener-bare-path
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: own-user-runner-excludes-farm-user-senders
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: farm-record-readers-uncovered
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: peer-list-old-match-rule
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: card8-falsifies-unedited-texts
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: pattern-cli-cobra-import-list
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: pattern-daemon-wakeups-undescribed
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: release-background-understates-script
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gateslot-config-texts-promise-install
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reworded-refusal-unlisted-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: deleted-method-keeps-caller
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: ownuser-offer-moves-sshd-port
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: downreason-names-refusing-verb
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: revoked-sender-dial-loop-continues
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: keyline-lock-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: dropped-subtest-token-check-lost
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: farmmodeargs-redundant-row
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1, the first round. The review raised 24 findings: F1 to F24, in the order of the keys above.

- **BLOCKING:** the sshd drop-in leaves unix-socket forwarding at its default (F1). TestFarmPair starts a farm server outside lymbin, against PATTERN-test-isolation (F2).
- **Design MEDIUMs:** root following planted files, a narrowed approval freeing a port too early, a wrong way forward from an older installed lym, one given-up forward draining the listener, a loopback candidate sent with port 0, a relay-started listener on a bare PATH, and uncovered readers of the farm machine record.
- **Decision MEDIUM:** the own-user runner leaves out senders that have a farm user.
- **Consistency MEDIUMs:** peer list's match rule, texts card 8 falsifies, and the PATTERN backgrounds for cli-cobra and daemon-wakeups.
- **LOW and NIT:** the rest are small consistency or scope gaps.

No relabels. All keys are new this round.
