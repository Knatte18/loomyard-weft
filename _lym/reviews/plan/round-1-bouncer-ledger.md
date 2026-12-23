---
round: 1
ledger:
  - key: own-user-farm-lease-bypasses-policyof
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: farm-hub-origin-check-dropped
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: peer-slots-fixtures-missing
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: setup-revision-test-missing
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: held-key-under-new-name-duplicates-entry
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: rename-leaves-host-key-file
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: own-user-wsl-stale-feed-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: wsl-kept-key-files-unbounded
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: peers-learned-card-oversized
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-all-block-forget-narrows-role
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: ssh-machine-not-counted-found
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: rename-keeps-discovery-key-mark
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stated-exchange-bounds-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: approval-text-search-misses-gateslot
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: removed-verbs-table-not-extended
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: lym-files-inventory-lacks-new-files
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: farm-user-server-survives-leave
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pending-constants-left-unread
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round: all 18 findings are new and open.
The keys follow the review's F1 to F18 in order.

Two block.
The own-user farm server reads the raw record as its policy, so the role and the block of cards 5 and 6 do not reach its leases.
Card 5 also drops the farm's check of the hub's origin while PATTERN-gate-farm stays in force; the choice between keeping the check and changing the entry is the run parent's.

The other design findings are the host key file a rename leaves behind and the size of card 7.
The kept-key growth behind the WSL port proxy also needs a choice, which may touch D4.
