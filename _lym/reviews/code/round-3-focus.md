---
round: 3
focus:
  - "`Runner.HasGateWaits` in `internal/shuttleengine/gatewaits.go` is called by the wiring tests in `internal/loomcli/wiring_seams_test.go`, `internal/webstercli/wiring_test.go` and `internal/gatecli/strandrig_test.go`. Does it satisfy `PATTERN-test-only-code`, including a matching entry in `testOnlyCodeAllowed` in `cmd/lym/testonlycode_linux_test.go` if the method is unreachable from every `main` package?"
  - "`waitSpan` in `internal/gatecli/detachspans.go` skips a record whose mtime is not after the window's start, and `reconstruct` in `internal/shuttleengine/attach.go` sets `createdAt` to the attach time. Is a gate call that began before a re-attach and is still waiting left out of the run's deadline as the answer key requires?"
  - "`front.run` in `internal/gatecli` records a wait's `until` as the call's deadline plus the grace, while `internal/gatecli/doc.go` and `_lym/landing/summary.md` say a wait with no end runs until the call's deadline. Does the text match the code?"
---
