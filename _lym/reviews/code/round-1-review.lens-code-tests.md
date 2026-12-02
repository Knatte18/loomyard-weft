```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that pins it.

**Per critical behaviour, the test that pins it:**
- **A command's environment holds `SHELL=/bin/sh` when the caller sends none.** Pinned by `TestRunnerMode/ACommandGetsTheRunsEnvironmentOverTheSentOne` (`internal/farmserve/runner_integration_linux_test.go:238`).
  - The sent entries at lines 209-210 hold no `SHELL`.
  - The host environment cannot hide a missing default. `gaterun` sets `cmd.Env` explicitly (`internal/gaterun/command.go:100`), and `child.go:60-62` falls back to `os.Environ()` only for a nil env, which `runRequest` never passes.
  - The `SESSION_ONLY` check at line 248 also shows that the runner's own environment does not leak into commands.
  - Against an unfixed runner, whose base holds only `PATH`, the assertion fails.
- **A command's environment holds `LANG=C.UTF-8` when the caller sends none.** Pinned by the same subtest at line 239, for the same reasons.
- **A sent entry still replaces `SHELL` or `LANG`.** No new test covers this, and none is needed.
  - It is the same `replaceEnv` path over `baseEnv` that the sent `PATH` already exercises at line 237, where `sentPath` replaces the runner's base `PATH`.
  - The diff adds no branch for these two names, so this is no separate critical behaviour.
- **The prebuild step's environment holds `SHELL` and `LANG`** (`runner.go:172`, `attempt.BuildEnv = baseEnv`). No test, and none is needed.
  - It is not critical: `go build` needs neither variable, and a break would land no wrong code, lose no data and corrupt no record or run state.

**Narrow tests the diff adds:** none. It adds two rows to the existing broad subtest's `want` map, not a new test.

**Findings:** none.

**Tool calls:** none. My context held everything the procedure needed.

**Throwaway repositories created:** none.
