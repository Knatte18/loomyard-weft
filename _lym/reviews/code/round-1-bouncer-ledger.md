---
round: 1
ledger:
  - key: cut-run-test-adds-forbidden-module-stand-ins
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: cut-run-test-ignores-run-shed-row-error
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: cut-run-test-hardcodes-foreign-pid-1
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cut-run-test-dead-driveralive-stub
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised four findings, all on `TestRun_FreshStartRespawnsTheChildOfACutRun` in `internal/dobbyengine/loop_test.go`.

- The test hand-writes or fakes things other modules own, against `PATTERN-test-stand-ins`, with no departure trailer or ruling reported.
  The parent chooses between a ruling that accepts the stand-ins and a rebuild with fewer of them.
- A `row.Call` error becomes a pass exit that nothing asserts on.
- The cut pass's pid is the literal 1.
- The `DriverAlive` stub is never reached.

The pid finding is moot if the stand-in finding is settled by dropping the hand-written marker.
