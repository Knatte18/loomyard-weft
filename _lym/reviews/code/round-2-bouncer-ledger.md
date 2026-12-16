---
round: 2
ledger:
    - key: cut-run-test-adds-forbidden-module-stand-ins
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: cut-run-test-ignores-run-shed-row-error
      rounds:
        - 1
      status: resolved
    - key: cut-run-test-hardcodes-foreign-pid-1
      rounds:
        - 1
      status: resolved
    - key: cut-run-test-dead-driveralive-stub
      rounds:
        - 1
      status: resolved
---
All findings so far are on `TestRun_FreshStartRespawnsTheChildOfACutRun` in `internal/dobbyengine/loop_test.go`.

- Round 1 raised four: forbidden stand-ins (`PATTERN-test-stand-ins`), an unasserted `row.Call` error, a literal pid 1, and an unreached `DriverAlive` stub.
- A ruling then accepted the `Spawn`, `DriverStrand` and `SpawnPass` stand-ins and ordered the hand-written spawn-confirmation marker and the faked child status removed.
- Round 2 reports the last three findings resolved.
  The stand-in finding stays open for the two removals, which are not built.
  The review's fix text spells out the edits, including bringing `_lym/landing/summary.md` in line, so it is marked mechanical.
  The review notes as unverified whether the changed test still fails once the code it covers is broken.
