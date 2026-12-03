---
round: 2
focus:
  - "Check that no wait among the farm listener's drain wait (`internal/farmlisten/drain.go`), the farm server's dial loop (`cmd/lymfarm/main.go` `serveOptions`) and the pair's wait for a replaced listener's drain (`internal/gatecli/pair.go`) can wake at an interval below one second, whatever `TestWait`, `Options.DrainWait` or `-test-backoff` hold, as `PATTERN-daemon-wakeups` requires."
  - "Check that a configured test wait below one second is floored with one Warn naming the key and the floor, and that the drain's floor between reads on a file event stays at one second."
  - "Check that the doc comments of `TestWait`, `TestWaitEnv`, `drainWhen`, `Options.DrainWait` and the Drain section of `internal/farmlisten/doc.go` match the floored behavior."
  - "Check that the figures quoted in `_lym/landing/summary.md` as measured with test waits match the waits the code now applies, and that `internal/gatecli/farmrun_integration_linux_test.go` still exercises the farm flows with the floored value."
---

The focus follows the one open finding of round 1.
