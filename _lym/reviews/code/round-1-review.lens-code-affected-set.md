```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change: the affected set, and whether the diff covers it**

1. `tenting.ForAgent` / `AgentConfinement` take `func() (tenting.Account, error)` in place of `func() (string, error)`.
   - Callers: `shuttleengine/tenter.go` `AgentConfinement`, `tentConfinement` and `claudecli/machine.go` `operatorLaunchInTenter`. Covered.
   - Tests: `export_test.go` `ForAgentUnder`, `tenting_test.go` `TestForAgent`, `agentpolicy_hub_linux_test.go`. Covered.
   - Rule docs: the `ForAgent` entry of `PATTERN-sole-parsers` still holds. Covered.
2. New placeholder `login_file`, and the refusal of `account_dir` without it.
   - `grants.yaml`, `docs/tenter-network.md`, the `tenternetdoc` test, `shuttleengine/doc.go`, the `tenting.go` package doc and the `TestTentAccount` declares string. All covered.
   - Parity against tenter's v0.8.0 fixture: the placeholders, the anthropic route's `credential`, the `headers` with no `Authorization`, no `authorization_tokens`, no `account-login`. Covered: the only differences from the fixture are comments, which the parity test ignores.
3. `OperatorLaunch.AccountDir` replaced by `OperatorLaunch.Tent`.
   - The one reader is `claudecli/machine.go`; the one writer is `accountregistry.go`. Covered.
   - `claudecli/machine_test.go` builds `OperatorLaunch{Binary: "claude"}` without the field. Covered: the `Tent` nil path returns an empty account.
4. `lym claude login` now always starts outside tenter.
   - `claudecli/doc.go` and the `machine.go` long help. Covered.
   - `docs/overview.md:850`. **Not covered.**
   - `pattern/PATTERN-tent-git-writes.md:82`. **Not covered.**
5. `SessionResumer.CheckResume` and `TranscriptCarrier.CarryTranscript` gain `confined bool`.
   - Every implementation and fake: `claudeengine`, `shuttlefake`, `fakes_test`, `gate_test`, `accountrelaunch_test`. Covered.
   - Callers: `crashresume.go`, and through it `run.go:652`, `crashresume.go:119`, `accountrelaunch.go:409` and `relaunch.go:56`. Covered.
6. `Spec.Confined` / `OpenSpec.Confined` are set by the runner.
   - Covered in `prepareLaunch`, `relaunchForReprompt` and `Open`.
   - `shuttleparity/prepare.go:106` calls `Prepare` without it. Acceptable: a parity probe of an unconfined launch.
7. `account.json` gains the `login_dir` key, with `omitempty`.
   - Readers: `readLaunchedAccount` users in `loginrenew.go` (`renewalAccount`, `LoginFile`), `accountGuardedLinks`, `accountGuardedPaths`, `accountswitch.go`, `accountrenew.go` and `transcriptread.go:151`.
   - `accountrenew.go` rewrites the record unconfined, which is fine because the next `Prepare` recomputes it.
   - The JSON tolerates the key under `PATTERN-tolerant-records`. Covered.
8. `accountGuardedPaths` no longer names the credentials file for a confined launch.
   - Test: `TestPrepare_AConfinedLaunch…`. Covered.
   - Doc comments on `Prepare` (`claudeengine.go:198`) and `OpenLaunch` (`command.go:~512`) still say "the account's plugin tree, settings and real credentials". **Not covered:** a confined launch names no credentials.
9. `LoginFile` now returns the real login file outside every grant.
   - Its only reader is `loginreplaced.go` `endedOnLoginReplaced`, which can no longer match under the shipped policy.
   - `shuttleengine/doc.go` was moved to past tense, but the `loginreplaced.go` header (lines 2-3), `DeathCauseLoginReplaced`'s comment (line 17) and the `ErrAgentDiedOnLoginReplaced` text (line 23) still describe tenter holding the login read-only, in the present tense. **Partly covered.** The summary declares the code "left as is".
10. New `lymdirs.ClaudeTentConfigDirName`, a directory under the user state dir that sessions can write.
    - `pattern/PATTERN-lym-files.md` "Machine-wide state" lists each user-state subdirectory lymdirs names, `ClaudeRegistryDirName` and `HostWaitDirName` among them. **Not covered:** the diff adds no bullet for `claude-tent`, a directory a confined session writes, which is unlike the other entries there.
    - The `grants.yaml` `lym-state-*` patterns do not match it. Covered.
11. Known config dirs now include the confined dirs.
    - Read by `SessionHolder`, `CarryTranscript`, `resumeConfigDir` and the transcript reader. `claudeengine/doc.go` was updated. Covered.
12. Commit messages: neither carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.
    - The `smoke_broker_test` fit drops its env-section precondition and its read-only account entries. This is a fixture change that follows the removed policy entries, not a loosened assertion. Covered.

**Findings**

1. MEDIUM, consistency: `docs/overview.md:850` still says the tenting switch starts the operator's own session from `lym claude run` and `lym claude login` under `lym tenter run`.
   - Evidence: `docs/overview.md:850`, against `claudecli/machine.go` `runOperatorSession(..., mayConfine=false)` for login.
   - Fix: say that only `lym claude run` starts under tenter, on the account's confined config dir, and that `lym claude login` always starts outside.
2. LOW, consistency: `pattern/PATTERN-tent-git-writes.md:82` gives an operator's `lym claude login` under tenter as an example of an unplaced session. Login never runs under tenter now.
   - Evidence: `pattern/PATTERN-tent-git-writes.md:82`.
   - Fix: drop `lym claude login` from the example.
3. LOW, consistency: the doc comments on `Prepare` and `OpenLaunch` claim the launch always names the account's real credentials as a guarded path, but a confined launch names none.
   - Evidence: the diff's `claudeengine.go` doc line "The launch names the account's plugin tree, settings and real credentials as paths its session must not write" and `command.go`'s matching line, against `accountGuardedPaths`, which leaves out credentials when `LoginDir != ""` (`claudeengine.go:~455`).
   - Fix: say credentials are named only for a launch on the account's own directory.
4. LOW, consistency: `loginreplaced.go:2-3,17,23` still state, in the present tense, that tenter holds a session's login file read-only. `LoginFile` now returns a file no grant mounts, so the comments and the error text describe behaviour the shipped policy no longer has. The diff moved only `shuttleengine/doc.go` to the past tense.
   - Evidence: `internal/shuttleengine/loginreplaced.go:2,17,23`; the diff's `shuttleengine/doc.go:236`.
   - Fix: word them like the `doc.go` line, as a policy that held the login read-only.
5. LOW, consistency (repository rule document): `PATTERN-lym-files`' Machine-wide state section lists each per-user state subdirectory `lymdirs` names, with what may reach it. The new `claude-tent` directory, which confined sessions write, gets no bullet.
   - Evidence: `pattern/PATTERN-lym-files.md`, the Machine-wide state bullets; `internal/lymdirs/dirs.go`, the new `ClaudeTentConfigDirName`.
   - Fix: add a bullet saying it holds one confined Claude config dir per account, which confined sessions write, holding a stand-in login only.

No throwaway repositories were created.

**Tool calls**
- Bash: the `run` help text, the `AccountKeeper.OperatorLaunch` doc, and a grep of docs/pattern for login-under-tenter and `claude-tent`. The manifest did not cover the pattern/ files beyond lym-files, sole-parsers and tent-exits, nor the run help.
- Bash: `pattern/PATTERN-tent-git-writes.md:78-86`, to read the context of the match the first grep found.
