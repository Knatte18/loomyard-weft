---
round: 1
focus:
  - "internal/loomcli/smoke_drivingsurface_test.go, every `runLoomCLIWithEnvNoFatal` call: does any verb of the scenarios still run under `skipWalkPush` or the shared state directory instead of the scenario's own env?"
  - "internal/loomcli/smoke_drivingsurface_test.go, the scenario that calls `scenarioEnv(t)` inline at its `loom start`: is the fresh home per call a problem when a later verb of the same scenario needs the same account state?"
  - "internal/loomcli/smoke_drivingsurface_test.go, `scenarioEnv` and `loggedInAccountEnv`: do `t.TempDir()` calls made inside the subtest or the parent scenario outlive the subprocesses, and does the env order let `HOME` and `XDG_STATE_HOME` reach the subprocess without being overridden by `skipWalkPush`?"
  - "Commit messages of the range: does the `Root-Cause:` trailer name the defect the diff removes, and does the commit body's claim about open reservations and the fallback cap carry evidence from the current code?"
  - "internal/loomcli/smoke_drivingsurface_test.go, new doc comment on `TestSmokeStatusStrandAcrossDriverSeeds`: does it follow the repository's comment conventions and name no tooling?"
---

Single-file test-only diff.
The record's change is the per-scenario isolation of the lym subprocesses' account state.
