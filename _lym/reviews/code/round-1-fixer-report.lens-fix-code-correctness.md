```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the code the fix changed (`farmRunRequest`, `callEnvEntries`, `rerunAfterFarm`, `TestFarmBar` and the two new integration rows) for correctness.

1. **LOW**, `internal/gatecli/farmattempt.go`, the new `names`/`callEnvEntries` block in `farmRunRequest`.
   - Summary: the build's env entries skip the `farmDroppedEnv` filter that `farmEnv` applies to the run's env, so the doc comment's claim "No command gets a variable that reaches a user session bus" no longer holds for the build.
   - Evidence: `callEnvEntries(env, names)` copies the call env's value for each tier env key and `GOFLAGS` straight into the build's `TierCommand.Env`. Only the path rewrite runs on them. Only a tier whose `env` names such a variable is affected, so this is unlikely in practice.
   - Duplicates: `GOFLAGS` is added to `names` unconditionally. A tier whose `env` also sets `GOFLAGS` makes `callEnvEntries` emit it twice with the same value. That is harmless.

Traced inputs:
- **`callEnvEntries`:** it takes the last entry per name, in the order of `names`, and skips names the env lacks. With call env `[GOFLAGS=a, GOFLAGS=b]` it returns `[GOFLAGS=b]`. The build's own entries come last, so they win, as they do locally.
- **`rerunAfterFarm`, build fails:** `runBuild` returns `buildFailed` with `e.buildFailure` set, so the new line prints and `report` calls `reportBlocked`.
- **`rerunAfterFarm`, shell does not start:** `runBuild` returns a refusal with `buildFailed` false, so no line prints and `report` halts. That is correct.
- **`TestFarmBar` with `buildOnly` and 0 invocations:** `buildOnly` is set from the row and the expected reason matches the earlier separate case. It still passed in the gate run (20 passed).
- **New integration rows:** the marker row and the blocked row both fail with the local build call disabled (`if false && …`). I saw this in the fixer's gate output. The marker row failed at the `ReadRunRecords` count because the rerun's build record went missing. The blocked row failed at the "local attempts = 1; want 0" check. Both pass with the call restored.
- **Callers:** no signature changed (`farmRunRequest`, `rerunAfterFarm`). `callEnvEntries` is new and called once.

No other findings. Nothing tests the F4 env behaviour itself. By the rubric that is not a finding, since a break there lands no wrong code and loses no data.

I made no further tool calls and created no throwaway repositories.
