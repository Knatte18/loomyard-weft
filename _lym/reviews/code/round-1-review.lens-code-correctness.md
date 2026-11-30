```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the committed diff (`7b93b045b..HEAD`, `internal/loomcli` tests).

**Per function or branch, the case I ran, and the verdict:**

- **`startOK` closure, first call** (`smoke_starttail_test.go:76-86`): `extraEnv` is nil. `env = append(append([]string{}, skipWalkPush...))` gives a fresh, non-nil copy of `[FABRIC_SKIP_PUSH=1 BOARD_SKIP_PUSH=1]`. `lymbin.RunWithEnv` sees non-nil `extraEnv`, so `cmd.Env = os.Environ()+env` (`lymbin.go:175-176`). The base passed `skipWalkPush` itself, so the child's environment is identical. Correct.
- **`startOK` closure, second call** with `TMUX=<socket_path>,<pid>,0`: `env` is the copy plus the `TMUX` entry. `os/exec` dedups on the key and keeps the last value, so the child sees reed's `TMUX` even when the test process inherited one. Correct.
- **`startOK` and `skipWalkPush` aliasing:** `skipWalkPush` is built as `append([]string{"FABRIC_SKIP_PUSH=1"}, skipBoardPush...)` (`smoke_helpers_test.go:54`), so its capacity can exceed its length. Appending to it directly could write into its shared backing array from parallel tests. The diff copies first, which avoids that. Correct.
- **`startOK` signature change** (variadic `args` became variadic `extraEnv`): both call sites (`smoke_starttail_test.go:88`, `:105`) pass no verb arguments, and `"loom", "start"` is fixed inside the closure. No caller loses an argument. Correct.
- **Dropped `t.Setenv("TMUX", …)`, steps that could have seen it:**
  - In the base, after `t.Setenv` ran, only three things could see `TMUX`: the second `lym loom start` child, the `reedAttachedClients` `tmux -L <socket> list-clients` exec, and cleanups.
  - The `-L` socket flag picks the server, so `TMUX` does not change `list-clients`.
  - `t.Setenv`'s restore was registered after `registerBootstrapTeardown`, so it ran before the teardown. The teardown never saw `TMUX` in the base either.
  - The one step that depended on `TMUX` still gets it, so the test can still fail the way its name rules out (an attaching start with no TTY exits non-zero, or changes the client list). Correct.
- **`t.Parallel` placement** in `smoke_attachprobe_test.go` (3), `smoke_driverstrand_test.go`, `smoke_gate_test.go`, `smoke_resumearming_test.go`, `smoke_starttail_test.go` (2) and `smoke_test.go` (2): each call follows `tiergate.Require` and `tmuxBinaryPath`. The skip case (tmux absent) runs `t.Skip` before `t.Parallel`, which is valid. The `tmuxPath` return value is still captured where it is used. None of these tests calls `t.Setenv` or `t.Chdir`, which would panic after `t.Parallel`. Correct.
- **Sequential subtests under a now-parallel parent** (`TestSmokeRunStandalone`, `TestSmokeBootstrapLifecycle`, `TestSmokeStepBootstrapWiring`): the subtests call no `t.Parallel`, so they still run in order on the parent's fixture. Teardown lookups stay keyed to this test's own state: `waitForFixtureProcessesToExit` scans this test's temp root, `findDriverPIDs` and `findStepPIDs` match on the worktree, and `findWatchdogPIDs` matches on the hub path. Correct.
- **`TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver`** (`integration_driverbootstrap_test.go:121`): the in-process `c.wire`, `reed.Up` and `startLLMDriverArm` write no environment variable and no package variable. The only package vars in `internal/loomcli` production files are read-only tables and errors. `claudeengine.LymBinary` is set once in `TestMain`. The tmux server sits on `reedengine.ServerName(h.Path)` for this test's own hub. Correct.
- **`TestDriverChoiceSingleSiteInvariant_OnlyLoomcliReadsTheSeedDriverField`** (`bootstrap_test.go:587`): it only reads repository files. No test in the package changes the working directory, and no production file of `internal/loomcli` calls `os.Chdir`. Correct.

**Findings:** none.

**Tool calls:** none. My inherited context already held every definition and call site this lens needed.
