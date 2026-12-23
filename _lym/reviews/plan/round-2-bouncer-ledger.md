---
round: 2
ledger:
  - key: own-user-farm-lease-bypasses-policyof
    rounds: [1]
    status: resolved
  - key: farm-hub-origin-check-dropped
    rounds: [1]
    status: resolved
  - key: peer-slots-fixtures-missing
    rounds: [1]
    status: resolved
  - key: setup-revision-test-missing
    rounds: [1]
    status: resolved
  - key: held-key-under-new-name-duplicates-entry
    rounds: [1]
    status: resolved
  - key: rename-leaves-host-key-file
    rounds: [1]
    status: resolved
  - key: own-user-wsl-stale-feed-way-forward
    rounds: [1]
    status: resolved
  - key: wsl-kept-key-files-unbounded
    rounds: [1]
    status: resolved
  - key: peers-learned-card-oversized
    rounds: [1]
    status: resolved
  - key: farm-all-block-forget-narrows-role
    rounds: [1]
    status: resolved
  - key: ssh-machine-not-counted-found
    rounds: [1]
    status: resolved
  - key: rename-keeps-discovery-key-mark
    rounds: [1]
    status: resolved
  - key: stated-exchange-bounds-too-narrow
    rounds: [1]
    status: resolved
  - key: approval-text-search-misses-gateslot
    rounds: [1]
    status: resolved
  - key: removed-verbs-table-not-extended
    rounds: [1]
    status: resolved
  - key: lym-files-inventory-lacks-new-files
    rounds: [1]
    status: resolved
  - key: farm-user-server-survives-leave
    rounds: [1]
    status: resolved
  - key: pending-constants-left-unread
    rounds: [1]
    status: resolved
---

Round 1 raised 18 findings, two of them BLOCKING; round 2 resolved all of them and raised none.

The farm's check of the hub stays until D7 replaces it, and proved keys of unrecorded callers stay outside the cap with the plan saying so.
Both were settled by `Added after Discussion (parent, 2026-12-23)` entries.

The round 2 review left two below-bar notes, not tracked as keys: `keptOffStays` missing from the targets of cards 8 and 10, and card 11's restart on own-user WSL without systemd.
