---
round: 3
focus:
  - "The board entry asks that a package missing from the hub's own cache fail the run with a refusal naming the package and a way forward. In `runFarmAttempt` (`internal/gatecli/farmattempt.go`) and `packageArchive` (`internal/farmlisten/dependencies.go`), does the code do that, including in a worktree whose local restore could reach a feed, and is every way forward the message names one that works and that agents' settings allow?"
  - "Trace every error `tree.Dependencies` can return into `runFarmAttempt`, `runFarm` (`internal/gatecli/farmroute.go`) and `runGreenAware` (`internal/gatecli/run.go`). Which refuse and which run the tier locally, does the Go missing-module case in `internal/gatecli/farmmodules_integration_linux_test.go` keep its behaviour, and what exit code, run record and lease or slot cleanup does a refused call leave?"
  - "Does the subtest `APackageThisMachineLacksFailsTheRunNamingIt` in `internal/gatecli/farmdotnet_integration_linux_test.go`, with any helper it calls, fail if the call falls back to a local run, and do its assertions and doc comments match what a refused call does?"
  - "Do `_lym/landing/summary.md` and the commit messages of the review range describe the missing-package behaviour, its door and its blast radius as the diff leaves them?"
---

These entries cover the missing-package behaviour and the code, test and description that depend on it.
