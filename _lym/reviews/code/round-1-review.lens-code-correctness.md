```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function, branch and error path the diff adds or changes with one concrete input.

**Per-function list**

1. **`internal/proc/processscope_linux.go:51` `capProcessMemoryPlatform`, new early return.** Correct.
   - **Both bus variables empty or absent:** `namesUserBus(nil)` reads `os.Environ()`. An entry such as `XDG_RUNTIME_DIR=` (nothing after the prefix) fails the `len(entry) > len(prefix)` check, so the function returns `false` (`memorycap_linux.go:202-211`). The error carries two `%w`, so `errors.Is` matches both `ErrMemoryCap` and `ErrNoUserBus`. Nothing is spawned.
   - **Host with a user bus:** the check returns true and the code goes on unchanged to `LookPath`. `busctl` is spawned through `exec.CommandContext` with a nil `Env`, so it inherits `os.Environ()`, the same environment `namesUserBus(nil)` read. The result is unchanged.
   - **`XDG_RUNTIME_DIR` set but no bus socket:** the code falls through to `busctl`, which fails. The error wraps `ErrMemoryCap` only and reed logs it at Warn, as before.
2. **`internal/reedengine/panememory.go:52` new `errors.Is(err, proc.ErrNoUserBus)` branch.** Correct.
   - **`ErrNoUserBus` error:** logged at Info, then return. The default stderr threshold is Warn, so stderr gets nothing.
   - **Missing `busctl`, or a refused scope:** the error does not wrap `ErrNoUserBus`, so it is logged at Warn.
   - **Windows `ErrUnsupported`:** logged at Warn.
   - **Pid-read failures (earlier lines):** still logged at Warn.
   - `capMemory` has one production filler, `proc.CapProcessMemory` (`lock.go:135`), so no other path logs the no-cap cause.
3. **`loggedInAccountEnv` (`smoke_helpers_test.go:67`), registry seeding run step by step.** Correct.
   - `HOME` points at a temp dir holding `.claude-account1/.credentials.json`, and `XDG_STATE_HOME` points at an empty temp dir.
   - `UserStateDir` takes `XDG_STATE_HOME`, finds no registry record, and goes to `updateRegistry`. `seedNumbers` then gets `claudeHomeDir()`, which is `HOME`, finds `.claude-account1`, and seeds `[1]`.
   - On Linux, `loggedIn` stats the credentials file and reports true.
   - Neither `claudeengine` nor `standalonestate` caches the home or state directory (no `sync.Once`), so a `t.Setenv` change is seen.
4. **`TestIntegrationDriverBootstrap_...`, `t.Setenv` from the helper's entries.** Correct.
   - The helper's `TempDir`s are registered first, so they are removed last, after `c.reed.Down`.
   - `KillOnCleanup` runs after the `Setenv`, so the pre-started tmux server inherits the fixture `HOME`.
5. **`TestSmokeDriverStrand_...`, `startEnv` passed to every `loom start`.** The environment reaches the process: `RunWithEnv` appends it after `os.Environ()`, and the last duplicate key wins. The cleanup order is a problem: see finding F1.
6. **`TestCapProcessMemory_AHostThatCannotReachTheUserManagerIsACapError` rows.** Correct, and neither row spawns anything.
   - **`NoUserBus`:** both bus variables are empty, so the early return gives an error that wraps `ErrNoUserBus` and names "names no user bus".
   - **`NoBusctlOnPath`:** `XDG_RUNTIME_DIR` is a temp dir and `PATH` is an empty temp dir, so `LookPath` fails with "is not on PATH" and the error does not wrap `ErrNoUserBus`.
7. **`TestLaunchStrandLocked_APaneThatCannotBeCappedStillLaunches` rows.** Correct.
   - **`TheUserManagerCannotCapThePane`:** with `PATH=""` and `XDG_RUNTIME_DIR` a temp dir, `LookPath` fails and the line is logged at WARN.
   - **`TheHostHasNoUserBus`:** Linux only. It hits the early return and logs at INFO.
   - **The pid rows:** they never reach the cap and log at WARN.
   - No row spawns, so the tests are clean for tier0.
8. **`runShell = "/bin/bash"`, set in `baseEnv` (`runner.go:134`).** A constant swap, so the data flow is unchanged. This assumes `/bin/bash` exists on the farm image; the change does not check that.

**Findings**

- **F1.** LOW · design · `internal/loomcli/smoke_driverstrand_test.go:203`
  - **Summary:** the fixture `HOME` and `XDG_STATE_HOME` temp dirs are removed before the bootstrap teardown kills the processes that `loom start` spawned with those variables.
  - **Evidence:** `loggedInAccountEnv` calls `t.TempDir()` at line 203, after `registerBootstrapTeardown` at line 199 (`smoke_test.go:93-106`). Cleanups run last-in, first-out, so the two directories are removed while the Go driver and the watchdog are still alive.
  - **Effect:** if one of those processes writes lym state under that `XDG_STATE_HOME` during removal, Go's `TempDir` RemoveAll can fail and report an error, making the test flaky. I did not confirm that any such process writes there. The in-process test does not have this problem, because it calls the helper first.
  - **Fix:** call `loggedInAccountEnv(t)` before `registerBootstrapTeardown`.

**Tool calls**

1. A grep for `registerBootstrapTeardown` and for cached home or state-directory lookups in `claudeengine` and `standalonestate`. My context had neither the teardown's cleanup order nor whether those lookups are cached.

I created no throwaway repositories.
