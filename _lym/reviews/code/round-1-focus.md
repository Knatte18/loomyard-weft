---
round: 1
focus:
  - "internal/proc/processscope_linux.go `capProcessMemoryPlatform`: settle whether `namesUserBus(nil)` reads the same environment `busctl` is later spawned with, and whether the new early return changes the result on a host that has a user bus."
  - "internal/reedengine/panememory.go: settle whether every path that logs the no-cap cause still logs it at Warn when the failure is not `proc.ErrNoUserBus`, and whether the Info path still leaves nothing on stderr that a verb's JSON caller parses."
  - "internal/loomcli `loggedInAccountEnv` and the two driver launch tests: settle whether the fixture HOME and XDG_STATE_HOME reach the launched process, whether the account registry seeds from the fixture as the helper comment claims, and whether the removed `t.Parallel()` and the `t.Setenv` leave no other test reading the real HOME."
  - "internal/farmserve/runner.go, doc.go and runner_integration_linux_test.go: settle whether `/bin/bash` is the only place the old `/bin/sh` SHELL value is still named, and whether the doc and the test pin agree with the constant."
  - "Scope against the decision record: the record's Idea says `TestRunnerMode` and Claude-account tests run locally, while the added decision seeds the account tests and leaves `TestRunnerMode` alone; settle whether the diff makes any change beyond the Goal and that decision (for example a tier or farm routing change)."
  - "Commit trailers: settle whether each `Root-Cause:` names the defect its commit's diff removes, and whether the `internal/proc` test changes loosen any assertion that exists at the review base without a `Loosened-Check:` trailer."
  - "Test economy: settle whether the new `internal/proc` and `internal/reedengine` test changes duplicate each other's coverage of the no-user-bus case, or assert a value computed the way the code computes it."
---

Seed focus from the decision record's Goal and its one added decision, read against the 13a9cfabe..HEAD diff.
