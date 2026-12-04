---
round: 2
focus:
  - "`internal/gaterun/attempt.go` (`RunAttempt`, the condition that calls `FirstPassed`) and `internal/gatecli/farmattempt_integration_linux_test.go#TestRunFarmAttempt`: does a test fail if a failed, stopped or timed-out first command's tree is kept and a later run of the same key skips the build?"
  - "`execution.farmBuild` in `internal/gatecli/farmroute.go` and `internal/gatecli/farmrun_integration_linux_test.go#TestFarmListenerLifeCycle`: does a test drive one real call sending two `shared_build` tiers to the farm, so that an empty or per-tier build key would fail it, and does it assert a single build and the reuse?"
  - "`internal/farmserve/runsession.go#keepBuild`: what can the run user leave at the run's `build` entry (symlink, file, directory), what ends up in the build store for each, and does the doc comment match?"
  - "`internal/farmserve/buildstore.go#layOut` and `layOutTree` in `internal/farmserve/runsession.go`: on a failed copy of a kept build, with emptying the tree succeeding or failing, can a run proceed on a partly filled tree, and is the run ended and cleaned up correctly when it cannot proceed?"
  - "`internal/gatecli/doc.go`, `docs/gate-farm.md`, `docs/dotnet-hub.md`, `docs/overview.md` and `internal/farmserve/doc.go`: do their statements about building once per call, the per-farm-machine store, the env and tree path a kept build was made under, and the cache bound and trim of kept builds match the code?"
---
