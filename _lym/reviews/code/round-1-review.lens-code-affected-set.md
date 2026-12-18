```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change in the diff, find what reads, calls, asserts or documents it, and flag any it leaves wrong.

**Per change, the set found, covered or not:**
- **`go.mod`/`go.sum` raised to tenter v0.13.0.**
  The set is the summary, commit `0ad2f02` and `docs/research/tent-grants-by-tool-query.md:381` ("require v0.12.0").
  The summary and commit are covered.
  The research line is a dated snapshot of the study, so it is not stale.
- **`grants.yaml` follows the v0.13.0 fixture** (`private` section, `nuget-packages` grant, `tmpdir` placeholder, grant and `env.keep` entry removed).
  - Covered: tenter's `cli/testdata/lym-agent/grants.yaml`, identical once comments are stripped; `TestAgentPolicy_MatchesTenterLymAgentTestData`, which gains a `private` row; `docs/tenter-network.md` `env.keep`; `internal/sandboxhub/runner.go` `agentPolicyEnvNames`; `docs/overview.md:862-867`.
  - Not covered: the study `tent-grants-by-tool-query` that this change acts on (finding 3).
  - Not covered: hubs whose approved `_tenter/grants.yaml` still declares `tmpdir` (finding 2).
- **Private home hides host paths outside every grant.**
  The set is the production account resolution inside a tent: `claudeengine/tentconfig.go:82` → `tentaccount.go:235` → `tenting.forAgent`, which fills `login_file`.
  Also tenter's `checkPlaceholderValue` and the hub test `agentpolicy_hub_linux_test.go:131-135`.
  Not covered (finding 1).
- **`PlaceholderTmpdir`, `Confinement.TempDir`, `tempDirEnv` and `startTempDir` removed.**
  The set is `paneline.go`, `Argv`, and `tenting_test.go`'s Line, Unwrap, Argv and ForAgent rows.
  A search finds no leftover reference in `internal`, `cmd`, `docs` or `pattern` outside `docs/research`. Covered.
- **`emptyAccountDir` now uses `lymtemp.SessionDir`.**
  The set is the `forAgent` doc, the `tentConfinement`, `codeRunConfinement` and `AgentConfinement` docs, and `pattern/PATTERN-lym-files.md:193`. Covered.
- **Doc and comment rewording in shuttleengine** (`doc.go`, `tenter.go`, `tentaccount.go`, log and error strings).
  No test asserts those strings (search of `internal`). Covered.
- **Commit messages.**
  `0ad2f02` states the v0.13.0 departure, which the record's added entry licenses, so no trailer is needed.
  `8210e3e` is a test-only "fix" that names no production defect (finding 1).
- **Declared PATTERN changes.** The directive declares none, so there is nothing to check.

**Findings:**

1. **BLOCKING, design.** Location: `internal/tenting/tenting.go` `forAgent`, where `login_file` is filled inside a tent. A related site is `internal/tenting/agentpolicy_hub_linux_test.go:131-135`.
   - Inside a session, lym's code-run start fills `login_file` with the account's real login path. That path is `filepath.Join(confined.LoginDir, credentialsFileName)` at `claudeengine/tentconfig.go:82`, carried through `tentaccount.go:235`.
   - Under v0.13.0's private home, no grant reaches that file, so the path does not exist inside the session. The policy comment says so: "outside ${account_dir} and every other grant" (`grants.yaml:73`).
   - tenter refuses such a value with "which does not resolve to an existing entry" (tenter v0.13.0 `internal/grants/placeholders.go:238-240`, `login_file: {kind: file}`). So every nested start a tented session makes, such as `lym gate test`, would be refused.
   - Commit `8210e3e` did not fix this in production. It changed the test's nested account to the stand-in `account.ConfigDir/.credentials.json`, which hides the break.
   - Fix: inside a tent, have `forAgent` fill `login_file` with a path the session holds. The test should then pass the production account shape and not a substituted one.

2. **MEDIUM, design.** Location: `internal/tenting/tenting.go` `forAgent` and `readGrantsSections`.
   - A hub whose approved policy still declares the removed `tmpdir` placeholder is no longer handled by lym. lym leaves `tmpdir` unfilled.
   - tenter then refuses with "the placeholder %s has no value; give it one with --set %s=&lt;path&gt;" (tenter `placeholders.go:214`). lym wraps that only as "fix what the wrapped tenter output names" (`shuttleengine/tenter.go:186`). That points the operator at a `--set` they cannot give.
   - The existing precedent for an outdated policy, `account_dir` without `login_file` (`tenting.go:381`), names `OutdatedAgentPolicyWayForward`.
   - Fix: refuse a declared `tmpdir` lym-side with `confinement.OutdatedAgentPolicyWayForward()`.

3. **BLOCKING (listed constraint `PATTERN-research-preamble`), consistency.** Location: `docs/research/tent-grants-by-tool-query.md` preamble, lines 3-9, and `docs/research/README.md:431-432`.
   - The study's "What breaks" item 1 asks to "require v0.12.0 and take its policy copy", and its kind 3 asks for a read-only grant on the host's package cache, met here by `~/.nuget/packages`. This diff does both.
   - The report still says `status: open` / "nothing has yet acted on the study", and so does its index entry.
   - The rule (`pattern/PATTERN-research-preamble.md`) says "A change that acts on a study ... updates the report's preamble and its index entry in the same change".
   - Fix: update both, with an outcome naming what this change acted on.

Tool calls:
1. grep for leftover `TMPDIR`, `tmpdir`, session-directory and version mentions: the manifest's search covered only the removed symbols, not docs, tests or version strings.
2. grep docs and pattern for NuGet, private places and `/tmp`, plus a read of the research index entry: the manifest held the study's preamble but not the docs NuGet affects or the index outcome line.
3. Read of tenter's unfilled-placeholder refusal and lym's `tenter.go` way-forward wrapping: the manifest lacked how an old policy that declares `tmpdir` is refused.
4. grep `claudeengine` for `CLAUDE_CODE_TMPDIR` and temp-dir fields: to check whether the account temp dir is affected by the private `/tmp`. Only a doc comment exists (`command.go:397`), which is outside the diff.
5. Same check against `command.go` and `account*.go`: confirmed there is no code behind that doc comment.

I created no throwaway repositories.
