---
round: 1
ledger:
  - key: flock-queue-unbounded
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: no-test-for-lock-ordering
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: probe-time-not-counted
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pattern-background-missing-ordering
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-remoteHost-test-message
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (first round, no prior ledger). Two MEDIUM decision findings (F1 flock queue unbounded, F2 no test for lock ordering) are left to the parent. Three LOW findings (F3 probe time, F4 pattern background, F5 stale test message) have mechanical fixes. Nothing is gating, so the loop converges.
