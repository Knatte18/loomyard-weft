---
round: 1
ledger:
  - key: loom-resume-parked-driver-unservable
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: broker-sender-placement-reads-all-reed-json
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: loom-driver-unarmed-no-bootstrap-lock
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: card1-grows-ratcheted-lifecycle-file
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: card10-test-stand-ins
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: tenter-guard-misses-gated-runners
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: webster-run-skips-fabric-sync
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: orch-run-wide-end-no-core-rule
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: replay-held-refuses-unbound-strands
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: place-refuses-over-stale-record
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: record-pane-mode-two-kill-sites
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: end-of-unbound-strand-refused-unlicensed
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: card8-two-tiers-no-files
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: overview-departures-not-in-decision-record
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: no-tenter-way-forward-offlinux-cause
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: card1-overclaims-record-bound-launch
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-doc-misses-creel-restart
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: strand-go-headroom-cards-1-2
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: card10-helper-file-ratcheted-neighbour
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: broker-runs-shared-across-hubs
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: design-wrong
---

Round 1 is the first review. It raised 20 findings, of which 5 are BLOCKING.

Findings are keyed to F1 through F20 in review order:

| ID | Key |
| --- | --- |
| F1 | loom-resume-parked-driver-unservable |
| F2 | broker-sender-placement-reads-all-reed-json |
| F3 | loom-driver-unarmed-no-bootstrap-lock |
| F4 | card1-grows-ratcheted-lifecycle-file |
| F5 | card10-test-stand-ins |
| F6 | tenter-guard-misses-gated-runners |
| F7 | webster-run-skips-fabric-sync |
| F8 | orch-run-wide-end-no-core-rule |
| F9 | replay-held-refuses-unbound-strands |
| F10 | place-refuses-over-stale-record |
| F11 | record-pane-mode-two-kill-sites |
| F12 | end-of-unbound-strand-refused-unlicensed |
| F13 | card8-two-tiers-no-files |
| F14 | overview-departures-not-in-decision-record |
| F15 | no-tenter-way-forward-offlinux-cause |
| F16 | card1-overclaims-record-bound-launch |
| F17 | overview-doc-misses-creel-restart |
| F18 | strand-go-headroom-cards-1-2 |
| F19 | card10-helper-file-ratcheted-neighbour |
| F20 | broker-runs-shared-across-hubs |

All are open. No class or severity was relabeled.
