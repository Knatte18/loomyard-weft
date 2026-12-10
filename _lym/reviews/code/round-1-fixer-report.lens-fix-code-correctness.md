```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fixer's code changes (fix-code-correctness lens).

**LOW: on the default config, the fix changes where `claude` is looked up.**
- **Changed code:** `internal/tenting/tenting.go` `Argv`, which now renders `run -- env … &lt;program&gt; &lt;args&gt;`. It is called from `internal/claudecli/machine.go` `operatorLaunchInTenter`.
- **What changed:** before the fix, tenter looked up `program` on the caller's PATH, which is its own step 4 ("It looks the program up on `PATH`"). Now tenter looks up `env` there instead. `env` then looks up `program` inside the confinement, using whatever PATH the policy's `env.keep`/`env.set` gives.
- **Why it matters:** `claudeengine.OperatorLaunch` sets `Binary` from `claudeBinary(...)`, and that defaults to the bare name `"claude"` (`internal/shuttleengine/claudeengine/command.go:90`; the template says empty "falls back to \"claude\" on PATH").
  - If the gate policy does not keep PATH, `env` falls back to its default search path. `claude` is usually installed under the home directory, so the start exits 127.
  - Before the fix, the same policy still started Claude.
  - Shuttle sessions already resolve a bare `claude` inside `sh -c`, so this matches the shuttle path. It is still a new requirement for `lym claude`.
- **Stale doc:** the line the fix added to `internal/claudecli/doc.go`, "so the policy must let the session run `env`", names only `env`. It does not say the kept PATH must also resolve a bare claude binary.
- **Way to close it:** either resolve `program` with `exec.LookPath` before wrapping it in `operatorLaunchInTenter`, or add the PATH requirement to that doc line.

Checked with no finding:
- **`Argv`:**
  - Env `{CLAUDE_CONFIG_DIR:/a, X:""}` gives `run -- env -u X CLAUDE_CONFIG_DIR=/a /usr/bin/claude --continue`. Removals come before assignments, which is the order `env` parses options and assignments in.
  - A nil env omits `env`.
  - The zero Confinement returns program and args unchanged.
- **Callers:** `machine.go` is the only caller of `Argv`, and it now passes `launch.Env`. Both `gateConfinement` callers pass a verb: `redfirst.go` passes `redFirstVerb`, and `run.go` passes `"gate test"`.
- **`Absence`:** on Linux it returns "no tenter is on PATH", the same text as before. The shuttle, gate and claudecli warnings build the same sentence as before on Linux, and the off-Linux one now names the real cause.
- **`startOperatorSession`:** it still sets `launch.Env` on the tenter process, which is harmless.
- **Red-check:** the parent's red-check showed `SetsTheEnvironmentInsideTenter` failing with the `-u` removal broken.

I created no throwaway repositories.

Tool calls:
1. Grep of the `OperatorLaunch` type and its fields in `shuttleengine`, to see what `Binary` and `Env` hold; my context did not show them.
2. Grep of where `claudeengine` builds `OperatorLaunch` and of the default claude binary, to see whether `Binary` can be a bare name; my context lacked this.
