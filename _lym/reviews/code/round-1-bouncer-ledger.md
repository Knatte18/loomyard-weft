---
round: 1
ledger:
  - key: two-relays-replace-each-others-links
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: forged-announcements-crowd-out-real-machines
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: discovery-rule-text-contradicts-relay-learning
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: farmwire-doc-omits-relay-frames
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: relayed-connections-per-peer-unbounded
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: refused-relay-warning-never-cleared
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: address-heard-during-ssh-round-waits
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: list-hides-claimants-of-linked-peer-name
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: guide-says-refused-host-key-shows-for-lan-peer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: guide-says-restart-waits-for-relayed-runs
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: peers-directory-list-lacks-local-network-record
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: ways-to-link-texts-outdated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: relay-wire-names-and-frames-unpinned
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round: all 13 findings are new and open, in the order F1 to F13 of that round's review.

The two that gate are in the relay link attempts (`openRelayed`) and in the handling of local network announcements (`hear`, `loginsTo`). The second changes how the found table admits and evicts entries and how logins are ordered, so its fix needs a fresh review. The rest are local corrections, mostly to documents and texts.
