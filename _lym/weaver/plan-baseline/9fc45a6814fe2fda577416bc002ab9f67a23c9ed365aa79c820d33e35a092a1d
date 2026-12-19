# Card 19 — codex-hook-table

**Create:**
- `internal/shuttleengine/codexengine/hookcmd_test.go`
- `plan:internal/shuttleengine/codexengine#TestHookCommands_RunUnderSh` -> `func TestHookCommands_RunUnderSh(t *testing.T)`

**Delete:**
- `internal/shuttleengine/codexengine/guards_run_test.go`
- `internal/shuttleengine/codexengine/hookrun_test.go`

**Uses:**
- `internal/shuttleengine/codexengine#runHook`
- `internal/shuttleengine/codexengine#writeExecutable`
- `internal/shuttleengine/codexengine#readText`
- `internal/shuttleengine/codexengine#sampleRefuseRaw`
- `internal/shuttleengine/codexengine#Codex.WakeIdle`

**After:**
- `15-codex-rig`

**Intent:**
Replace the tests of `guards_run_test.go` and `hookrun_test.go` with one `tier1` table test (D5), `TestHookCommands_RunUnderSh` in the new `tier1` file `internal/shuttleengine/codexengine/hookcmd_test.go`.
Each row runs, under `sh`, one rendered command per guard or hook kind and per shell-side branch a replaced test asserted.
Card 15 moved the files' helpers into `fixture_test.go`, so both files hold only tests and are deleted.

Where each deleted test goes:

- `TestQuestionDenyCommand_DeniesAQuestionTool`: rows for a tool name ending in `request_user_input` or `request_user_input_async`, with a namespace prefix or not, which print the deny, and another tool and a Bash command naming it, which print `{}`; its `//testtiming:keep` marker goes with it.
- `TestGuardCommand_DeniesAMatchingCommand`: a row per rendered guard kind of `installedGuards`, matching and not, including a multi-pattern row such as `shell-edit` and a single-quote pattern.
- `TestGuardCommand_PythonRowAsksTheHubOnAMatch`: rows for a stub `lym` that allows, one that denies, no `lym` at the path, and a non-python command that never runs `lym`.
- `TestHookCommands_RecordAndStamp`: rows for the SessionStart, UserPromptSubmit and Stop recording hooks, each appending to `events.jsonl`, printing `{}` and parsing back, and for the activity hook touching the stamp.
- `TestCreelHookCommands`: rows for the creel mail hook and the merged Stop hook with the flag on or off and `hook-read` handing out mail or nothing, with whether the turn end is recorded.
- `TestWakeIdle`: rows driving `Codex.WakeIdle` over a stand-in codex, for a queued wake, a payload with no session id, and a failing queue carrying its output.
  Those rows set `LYM_CODEX_BINARY` and `CODEX_HOME`, so the table itself does not call `t.Parallel`, and a comment at the test names that state.
  Every other row's subtest calls `t.Parallel`, so the guard and hook rows run in parallel once the serial `WakeIdle` rows are done, as their replaced tests did.

`TestInstalledGuards_CoverEveryRow` in `guards_test.go`, the check that the installed guards cover every shell-guard row, stays (D6).
Each row starts one command, so the package's `tier1` process count, read as D7 says, is not above its before figure.

**ImpactSummary:** Test-only in `codexengine`: the tests of `guards_run_test.go` and `hookrun_test.go` are replaced by one table test in the new `hookcmd_test.go`, and both files are deleted; production code is untouched.
