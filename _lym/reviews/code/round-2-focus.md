---
round: 2
focus:
  - "`TestRunBuild` in `internal/gatecli/tierrun_test.go` and the build's exit-code read through `gaterun.TierExitCode` in `internal/gatecli/build.go`: does a test fail if a build shell killed directly by a crash signal stops being rerun?"
  - "`rerunCrashedBuild` in `internal/gatecli/build.go`: when the rerun is announced but cannot start, what does the caller see on stderr?"
  - "`budgetRerun` in `internal/gatecli/budget.go`: is the host load read only where its value is used, for local runs, farm runs and a farm re-run that falls back to this machine?"
  - "`_lym/landing/summary.md`: do the `## Merge danger` door and blast radius, and the idle-host timing claim, match what the diff changes and what its evidence shows?"
---
