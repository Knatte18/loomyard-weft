---
round: 1
ledger:
  - key: same-origin-hubs-share-farm-key
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: daemon-wakeups-pattern-lists-deleted-loops
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: lym-files-pattern-describes-removed-state
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: deleted-tests-lack-loosened-check-trailers
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d13-laptop-swap-criterion-not-run
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: farmkeep-missing-from-unbounded-wait-guard
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: link-frame-farms-does-not-wake-keeper
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-daemon-reload-never-repeated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farm-request-burst-ends-link-with-many-failing-hubs
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: setup-script-still-serves-removed-forward
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: sole-parsers-names-stored-pairing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: testkit-docstrings-name-handoff-socket
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: comments-still-say-farm-dials
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the reviewer approved, with 13 findings and none BLOCKING.
The one gating item is the farm connection key that does not tell apart two hubs of one origin.
Its fix adds a hub name to a wire message and to the key, so it needs a fresh review.

The rest are three further LOW design gaps (keeper wake, daemon reload, request bound), stale records and comments after the removed forward, and missing Loosened-Check trailers.
Two items need the run's parent to choose: the unrun laptop swap criterion, and whether the root setup script keeps serving the removed forward.
