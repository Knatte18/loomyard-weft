---
round: 1
focus:
  - "internal/farmserve/runner.go `runRequest`: does a sent entry still override `SHELL` and `LANG`, given the order of baseEnv, the sent entries and the final override set?"
  - "internal/farmserve/runner_integration_linux_test.go `ACommandGetsTheRunsEnvironmentOverTheSentOne`: does the expected map still check what the subtest name says, and could `SHELL` and `LANG` in the sent entries or the host environment mask a missing runner default?"
  - "internal/farmserve/runner.go: is the base environment also what the build step's commands receive, or only the run's commands, and does the new `doc.go` sentence match that?"
  - "Commit 9d17be8c5 `Root-Cause:` trailer: does it name the defect the diff removes, with the answer key's two causes (no `SHELL`, no UTF-8 locale) both covered?"
  - "Scope against the answer key: the diff makes no farm proof call and no change-description figures, as the parent's added decision rules; check nothing outside the runner, its doc and its test changed."
---

Small diff in one package: two base-environment variables, a doc sentence and two test assertions.
The red-first overlay limit is recorded as an accepted No test seam entry, so it is no subject.
