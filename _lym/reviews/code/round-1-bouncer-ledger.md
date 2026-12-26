---
round: 1
ledger:
  - key: relay-test-failure-log-misreports-run-end
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1: one LOW `design` finding (F1).
The failure log of the relay test can say the relay returned by itself after a row's own `stop()`, and prints a nil result for a run that never started or never returned.
The finding text fixes the correction in full, in `internal/slackengine/relay_test.go`, with no assertion change.
