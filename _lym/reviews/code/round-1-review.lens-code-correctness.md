```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with one concrete input. One LOW finding; everything else is correct.

**Per function or branch: the case I ran, and the result**

- `gitexec.gitCommandLine` with `freezeSkipped=true`, on Linux, not tented, and a start registered. The new check at `freeze.go:104` returns `(program, argv, false, nil)` before `startRegistered` or `lymBinary` runs. Correct. With `freezeSkipped=false` the function behaves exactly as before, so callers outside the farm still go through the freeze verb. Correct.
- `gitexec.SkipFreeze` and `SkipFreezeForTest`: the flag is set with an atomic store. The test's cleanup stores `false`. The test is not parallel, and the comment at `freeze_linux_test.go:113` says why. Correct.
- `runFarm` (`cmd/lym/farm.go:161`) for each mode: serve, `--probe`, run, commands and refuse-release. `SkipFreeze` runs before the switch.
  - `RunInit` starts the commands process as `selfExecutable farm commands …` (`namespace_linux.go:262`), so that process enters `runFarm` again and skips too.
  - `farmserve`'s `RunAttempt` runs inside that commands process.
  - The tree store's `gitrepo` calls and the `VersionLine` call in `provision.go` run in the serve process.
  - Every farm git path is covered. Correct.
- `gaterun.UntrackedFiles`:
  - Root outside any repository: git fails, and the function returns `(nil, err)`. Correct.
  - Empty listing: `""` splits to `[""]`, the empty path is skipped, and it returns an empty map and `nil`. Correct.
- `gaterun.StrayLine`:
  - The listing after the run fails: returns `("", err)`. Correct.
  - No new files: `("", nil)`. Correct.
  - New files: the sorted line and `nil`. Correct.
- `gaterun.UncheckedLine` with a cause that holds a trailing `\n`: the newline becomes a space, so the warning stays one line, with at most a stray space before `;`. Callers always pass a non-nil cause. Correct.
- `gaterun.RunAttempt`:
  - The listing before the commands fails: the warning goes straight to `output`, before `shared` or the guards exist, so nothing writes concurrently. The later `listErr == nil` check skips the listing after the run. Correct.
  - The listing before succeeds and the one after fails: the warning goes through `shared` once the commands have ended, and `StrayLine` stays `""`, so the result's outcome is unchanged. Correct.
  - A failed prebuild or a shell that cannot start returns early with no listing after the run. That behaviour is unchanged.
- `gaterun.warnUnchecked` when the write to `output` fails: it logs at Warn and does not panic. Correct.
- `gatecli.listUntrackedOrWarn`:
  - `list` fails: it warns on stderr and the log, then returns `(nil, false)`.
  - `list` succeeds: it returns `(files, true)`.
  - Correct for every caller: `untrackedBeforeRun`, `execution.untrackedFiles`, the farm route's local rerun at `farmroute.go:757`, `run.go:689` and the budget rerun at `budget.go:404`.
- `gatecli.warnUnchecked` with `request.stderr == nil`: `printLine` returns early and the warning is still logged. Correct.
- `gatecli.untrackedBeforeRun`:
  - No invocations: `(nil, false)` and no warning. Correct.
  - Root that is no repository: the warning on stderr, then `(nil, false)`. Correct.
- `gatecli.runTierChecked`:
  - The listing after a passing run fails: the warning is appended to the log and printed, the exit code stays 0, and no cause is added. This matches the doc. Correct.
  - Refusal, or `listed=false`: returns early, as before. Correct.
- `run.go:689` with retries: one listing feeds every retry, so the warning prints once per call. Correct.
- The budget rerun (`budget.go:404`) lists again, so a broken listing prints the warning once more for the rerun. That is noise, not a wrong result.
- The `runTierUnlisted` test helper calls `runTierChecked(..., nil, false)`. For a root outside any repository, this matches the old `runTier`, which then gave `listed=false`. Correct.
- The farm rig wraps the server in `env XDG_RUNTIME_DIR=…`, inside the umask shell when both are set.
  - `startFarmProcess` runs `exec.Command(argv[0], …)` with `env`, which is resolved on PATH.
  - `env` and `sh` both exec in place, so the server keeps the pid.
  - Correct.
- `TestFarmWorktreeFlowsOnOneLiveFarm` registers a stale start over an unrelated tree.
  - Without the fix, the runner's listing goes through the freeze verb inside the namespaces, fails, and tier7 exits 0 where 1 is wanted.
  - With the fix the listing runs directly.
  - The test would fail without the fix. Correct, on the code path as read; I did not run the test.
- The `FreezeSkipped` row: a start over the repository with the freeze skipped expects the commit to go through. Without the fix the verb would refuse it, so the row would fail. Correct.

**Findings**

1. LOW, design. Location: `internal/gatecli/tierrun.go:142-148` (`listUntrackedOrWarn`, reached through `untrackedBeforeRun` and `execution.untrackedFiles`).
   - Summary: when the listing before a local run fails, the not-checked warning goes only to stderr and the lym log. It never reaches the run's `result.log`, so the tier's saved run log looks like a checked run. When the listing after the run fails, `runTierChecked` does append the warning to `result.log`.
   - Evidence: `tierrun.go:142-148` only calls `warnUnchecked`, and `listed=false` makes `runTierChecked` return at `tierrun.go:202` without touching the log. Compare the post-run branch at `tierrun.go:205`.

Throwaway repositories created: none.

Tool calls:
1. `grep` and `sed` over `lymbin/farm_linux.go` (`StartFarm` argv handling), `logger.Warn`'s signature, `budget.go:395-412` and `run.go:680-695`. My context lacked how the rig's `env`-prefixed argv is started, and the rerun callers of `untrackedFiles`.
2. `grep` for production callers of `RunAttempt`. My context lacked whether local gatecli runs also reach `RunAttempt` and would list, and warn, twice; only the farm reaches it.
