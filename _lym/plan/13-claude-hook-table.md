# Card 13 — claude-hook-table

**Create:**
- `plan:internal/shuttleengine/claudeengine#TestHookCommands_RunUnderTheirShell` -> `func TestHookCommands_RunUnderTheirShell(t *testing.T)`

**Delete:**
- `internal/shuttleengine/claudeengine#TestRecordingHooks_AppendStampThenPayload`
- `internal/shuttleengine/claudeengine#TestTurnHook_GetsThePayloadAndTheEngineNameWithoutPrinting`
- `internal/shuttleengine/claudeengine#TestTurnHook_LeavesTheCommandsExitStatusToTheRecording`
- `internal/shuttleengine/claudeengine#TestTurnHook_MergedCreelStopRunsItOnEveryTurnEnd`
- `internal/shuttleengine/claudeengine#TestStandingDenies_RenderedCommandsGrepThePayload`
- `internal/shuttleengine/claudeengine#TestShellGuardDenies_PythonRowAsksTheHubOnAMatch`
- `internal/shuttleengine/claudeengine#TestCreelMailHook_RunsLymOnlyWhenTheStrandsFlagStands`
- `internal/shuttleengine/claudeengine#TestCreelStopHook_RecordsATurnEndOnlyWithoutABlock`
- `internal/shuttleengine/claudeengine/pluginhook_integration_test.go`
- `internal/shuttleengine/claudeengine/statusline_integration_test.go`
- `internal/shuttleengine/claudeengine/envfile_integration_test.go`

**Uses:**
- `internal/shuttleengine/claudeengine#RunPluginHook`
- `internal/shuttleengine/claudeengine#runHookCommand`
- `internal/shuttleengine/claudeengine#recordingHookCommands`
- `internal/shuttleengine/claudeengine#turnHookFixture`
- `internal/shuttleengine/claudeengine#newTurnHookFixture`
- `internal/shuttleengine/claudeengine#paddedPayload`

**After:**
- `10-claude-rig`

**Intent:**
Replace `claudeengine`'s `tier1` hook, plugin-hook, status-line and env-file tests with one `tier1` table test (D5), `TestHookCommands_RunUnderTheirShell` in `hookcmd_integration_test.go`.
Each row runs one rendered command per hook kind and per shell-side branch a replaced test asserted, under the shell that test ran it in: `sh`, or `bash` for the env-file kind.

Where each deleted test goes:

- `TestRecordingHooks_AppendStampThenPayload`: a row per recording hook's round trip, plus the rows where `date` fails (the payload still appended, with no time) and where the events file is unwritable.
- `TestTurnHook_GetsThePayloadAndTheEngineNameWithoutPrinting`: rows for the prompt and Stop turn hooks.
- `TestTurnHook_LeavesTheCommandsExitStatusToTheRecording`: a row of a composed command with a failing turn hook.
- `TestTurnHook_MergedCreelStopRunsItOnEveryTurnEnd` and `TestCreelStopHook_RecordsATurnEndOnlyWithoutABlock`: rows of the merged creel Stop command, with and without a block.
- `TestStandingDenies_RenderedCommandsGrepThePayload`: a row per standing deny kind it rendered, `machine-sleep`, `shell-edit` and `computed-rm`, matching and not.
- `TestShellGuardDenies_PythonRowAsksTheHubOnAMatch`: rows for allowed by the hub, denied by the hub, no `lym` at the path, a project directory that cannot be entered, and no python command.
- `TestCreelMailHook_RunsLymOnlyWhenTheStrandsFlagStands`: rows for the strand's own flag, another strand's flag, an empty name and an unset name, for the mail hook and the idle waiter hook.
- `TestRunPluginHook`, the one test of `pluginhook_integration_test.go`: rows driving `RunPluginHook` for its output, a failing command's exit error, a timeout, and a timeout ending a child the hook's shell forked.
  `pluginHookDeadline` and `requireProcessGone` move with them into `hookcmd_integration_test.go`.
  `requireProcessGone` calls `syscall.Kill` and `syscall.ESRCH`, which Windows lacks, and the deleted file built only `!windows`;
  so `hookcmd_integration_test.go` takes the build constraint `//go:build !windows`, a platform term `PATTERN-test-speed` allows.
  Every row of the table runs a command under `sh` or `bash`, which the package's Windows build never ran either.
- `TestStatusLineCommand_PrintsTheCachedLineUntilItFallsDue`, the one test of `statusline_integration_test.go`: rows for a standing cache, a due cache, a missing cache and an unreadable cache; `cacheDue` and `cacheText` move with them.
- `TestEnvFile_DefaultStdinIsDevNull`, the one test of `envfile_integration_test.go`: `bash` rows for the default stdin, a command's own stdin, and `PATH` putting `LYM_BIN`'s directory ahead of a decoy `lym` with the git shim directory ahead of that; `writeExecutable` moves with them.

The three emptied files are deleted.
Each row starts one command, so the package's `tier1` process count, read as D7 says, is not above its before figure; the plugin-hook rows start theirs through `os/exec` inside `RunPluginHook` and go uncounted before and after.

**ImpactSummary:** Test-only in `claudeengine`: the hook, plugin-hook, status-line and env-file tests are replaced by one table test in `hookcmd_integration_test.go`, and the emptied files are deleted; production code is untouched.
