---
round: 1
ledger:
  - key: empty-pool-grants-zero-slot-run
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: shrunk-pool-negative-peer-slots
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-status-stale-farm-pool
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-scheduler-test-count
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: the review approved the diff as making the change the record asks for, with five findings left.

- Two are scheduler edge cases that the live pool resize opens in `lymnet/farmserve/scheduler.go`.
  A pool of 0 can grant a queued request with no slot (gating).
  A shrunk pool can report a negative slot count to a peer.
- One is `lym gate status` showing the pool as it was at connect.
- Two are inaccuracies in `_lym/landing/summary.md`: the scheduler test count and the blast radius.
