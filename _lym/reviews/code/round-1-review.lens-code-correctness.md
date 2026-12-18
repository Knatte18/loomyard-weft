```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff changes with one concrete input.

**Per function or branch, the case run, and the verdict**

- `tenting.forAgent`, account branch inside a tent (`Inside()` true), as reached in production from `CodeRunConfinement` → `codeRunTentAccount` → `strandTentAccount` → `claudeengine.tentAccountOf`.
  - Case: a session on account 1, `LoginFile` = `~/.claude-account1/.credentials.json`, then `lym gate test` from inside the session.
  - `values[login_file]` is set to the real login path.
  - The outer start's private home holds only grant targets, and no grant reaches the login file, so the path does not exist inside the session.
  - The nested start's `prepareStart` → `FillPlaceholders` → `checkPlaceholderValue` refuses with "which does not resolve to an existing entry". The nested start never reads the credential anyway.
  - **Wrong**: every code run from a tented session is refused.
- `tenting.forAgent` with a policy still declaring `tmpdir` (a hub's approved `_tenter/grants.yaml` from before this change).
  - Case: `declared = {lym_temp, creel_dir, tmpdir, ...}`.
  - The temp block fills `lym_temp` and `creel_dir` and leaves `tmpdir` unset.
  - tenter refuses the declared placeholder with no value. No lym code catches this and names `OutdatedAgentPolicyWayForward`; grep finds that helper only on the account/login and git-write paths.
  - **Wrong**: misreported refusal with no way forward.
- `tenting.forAgent` temp block, `declared = {lym_temp}` only: root is filled and no creel dir is made. Correct. `tempRoot` failing: wrapped error returned. Correct.
- `tenting.forAgent` temp block, `declared = {creel_dir}` and `MkdirPrivate` failing: wrapped error returned, no partial `Values` set. Correct.
- `tenting.emptyAccountDir`, inside the session:
  - `TMPDIR` is unset (not in `env.keep`), so the root resolves to `/tmp/lym-&lt;uid&gt;`, under the `lym_temp` [read, write] grant.
  - `sessionOwner` = `lymtemp.Dir()` run dir, which exists, so `SessionDir` and `MkdirTemp` succeed. Correct.
  - With `sessionOwner` missing, `SessionDir` errors and the error is wrapped. Correct.
- `Confinement.LineWithEnv`:
  - `{Tenter, nothing else}`, `env` nil: no `env` program. Correct.
  - `{Session: true}`: `env` with `LYM_TENTED=1`. Correct.
- `Confinement.Argv`:
  - `{Tenter}`, `env` nil: the condition is false and `argv` is `tenter run -- program`. Correct.
  - `{Env: {X: ""}}`: removal kept. Correct.
- `shuttleengine.CodeRunConfinement`, `lymtemp.Dir` failing: only the message text changed. Correct.
- `strandSessionOwner`: only the log text changed. Correct.
- `sandboxhub` `agentPolicyEnvNames` without `TMPDIR`: the host child falls back to the system default temp directory. Correct.
- `TestForAgent` `CreatesTheDirsUnderTheTempRoot` row: still pins `lym_temp` and `creel/` exactly. Correct.
- `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount`: the nested start now gets `LoginFile` = the stand-in in `account_dir`. Production never passes that shape (see finding 1).
  - **Wrong**: the test passes while the production path fails.

**Findings**

1. **BLOCKING**, design, `internal/tenting/tenting.go` (`forAgent`, `values[PlaceholderLoginFile] = resolved.LoginFile` in the account branch).
   - Summary: inside a tent, the nested start's `login_file` is still the account's real login file, which the session's private home hides, so tenter refuses every nested start (`lym gate test`, `card-verify`, plan Verify lines, Drift run from a tented session).
   - The hub test was changed to pass the stand-in instead of fixing production, which hides the break.
   - Evidence:
     - tenter v0.13.0 `cli/command.go:819`: `prepareStart` calls `FillPlaceholders` for every start, nested included.
     - tenter v0.13.0 `internal/grants/placeholders.go:238-248`: a missing path is refused.
     - `internal/tenting/agentpolicy/grants.yaml:73-74`: `login_file: {kind: file}`, outside every grant.
     - `internal/shuttleengine/claudeengine/tentconfig.go:82`: `LoginFile: filepath.Join(confined.LoginDir, credentialsFileName)`, the real one.
     - `internal/tenting/agentpolicy_hub_linux_test.go:134-135`: the test substitutes `account.ConfigDir/.credentials.json`.
   - Fix direction: inside a tent, `forAgent` fills `login_file` with a file the session holds, such as the stand-in in the session's `account_dir`. The nested start reads no route credential. Revert the test to the production account shape.
2. **MEDIUM**, design, `internal/tenting/tenting.go` (`forAgent` temp block; `PlaceholderTmpdir` removed).
   - Summary: a hub whose approved policy predates this change still declares `tmpdir`. lym now leaves it unfilled, so every session start fails with tenter's bare "declared placeholder with no value" refusal instead of `OutdatedAgentPolicyWayForward`.
   - Evidence:
     - `internal/tenting/tenting.go:326`: "tenter refuses a declared placeholder with no value".
     - Grep finds `OutdatedAgentPolicyWayForward` used only at `tenting.go:381` and `shuttleengine/tenter.go:227`.
   - Fix direction: when the policy declares an unknown placeholder such as `tmpdir`, refuse in `forAgent` with the outdated-policy way forward.

No throwaway repositories were created.

Tool calls:
1. Grep of tenter v0.13.0 for `FillPlaceholders` and `checkPlaceholderValue` callers: the manifest held the value check but not whether a start, nested included, runs it.
2. Read of tenter `cli/command.go:795-830`, `prepareStart`: to confirm the fill runs for nested starts.
3. Grep of lym tenting and shuttleengine for handling of an unfilled or stale placeholder: to see whether a stale `tmpdir` policy gets a lym way forward.
