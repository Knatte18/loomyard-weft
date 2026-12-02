```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff, walking each function and branch it adds or changes with a concrete case.

**Functions and branches:**
- **The diff changes none.** It is one new Markdown file, `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md`, so there is no function, branch or error path of its own to run.
- **The proposed fix, run against the code it names.** Case: `SHELL=/bin/sh` and `LANG=C.UTF-8` added to `baseEnv`, with the caller sending no `SHELL` and no `LANG`. This is correct.
  - `farmEnv` (`internal/gatecli/farmattempt.go:223`) drops every entry the session holds unchanged, so neither variable is sent.
  - `replaceEnv(baseEnv, request.Env)` (`internal/farmserve/runner.go:133`) then keeps both base entries.
  - The final `Set` from `runSettings` (`runner.go:191`) sets neither, and `Unset: sessionBusEnv` removes only the session-bus variables, so the command gets both.
- **The same fix with a sent `SHELL=/bin/bash`.** This is correct. `replaceEnv` drops the base `SHELL` and appends the sent one, so the report's "a sent entry can still override them" (report line 149) holds.
- **The same fix seen from the prebuild path.** No defect. `attempt.BuildEnv = baseEnv` (`runner.go:153`) means builds get the two variables too, and that is harmless to `go build`.

**Findings:** none.

**Tool calls:** none made. The inherited context already held `runRequest`, `runSettings`, `farmEnv` and the `TestRunnerMode` subtest.

**Throwaway repositories:** none created.
