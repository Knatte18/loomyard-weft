---
round: 2
focus:
  - "In `internal/gatecli/report.go` (`runReport`), do a call's test counts stay right when one tier of one call writes two run records, through `retryTier` in `internal/gatecli/tierrun.go` or `rerunAfterFarm` in `internal/gatecli/farmroute.go`, including a rerun that is abandoned, has no verdict or is a build, and the call's date? Do the report help text, the `runReport` doc and `internal/gatecli/doc.go` describe what the code does?"
  - "In `internal/gatecli/tierrun_spawn_test.go` (`TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff`), can the lowered process-wide soft core limit reach another test's child processes, such as the crashing shells of `TestExitCodeOf` in `internal/gatecli/exitcode_integration_test.go`, and does each row fail when its own spawn path does not set the limit?"
  - "Do the statements in `internal/gatecli/doc.go` about the shells' core limit and about where run records live hold against `internal/gaterun` and `runLogDirOf`?"
---
