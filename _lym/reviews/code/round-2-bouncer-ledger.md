---
round: 2
ledger:
  - key: flock-queue-unbounded
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: no-test-for-lock-ordering
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: probe-time-not-counted
    rounds: [1]
    status: resolved
  - key: pattern-background-missing-ordering
    rounds: [1]
    status: resolved
  - key: stale-remoteHost-test-message
    rounds: [1]
    status: resolved
---

Round 1 raised five findings, none gating. Round 2 resolved the three LOW ones: probe time now counts toward the limit, the PATTERN background states the lock order, and the test message is corrected.

Two stay open. The unbounded flock wait is accepted by ruling `arbiter-r1-7a2edc` and needs no code change; it is carried only because no added entry settles it. The test of the lock's host-wait order, ruled in scope by `arbiter-r1-45fa13`, is still not built. Neither is gating, so the loop converges.
