---
round: 1
ledger:
  - key: ghrec-transport-failure-row-duplicates-existing-coverage
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
---

Round 1 raised one finding (F1).
The `TransportFailure` row of `TestReplay_FailsWithTheTextTheClientReadWhenRecorded` in `internal/testkit/ghrec/recordings_test.go` repeats what `TestRecorderAndReplay_BindTheTestsOwnValues` already pins.
The change description names the transport failure alongside the failed body read, and the finding asks to drop that part with the row.
Severity was raised from LOW to BLOCKING because the finding cites `PATTERN-test-speed`.
