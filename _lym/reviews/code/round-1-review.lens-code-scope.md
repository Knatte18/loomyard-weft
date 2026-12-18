```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each hunk of the diff to the decision record's goal points and `Added after Discussion` entries.

## Per decision: the changes that build it

- **G1: raise `github.com/Knatte18/tenter` in `go.mod`, with `go.sum`.** Built by C1. A2 changes the target version.
- **G2: adapt every lym call site and test that the new tenter API or fixture breaks.** Built by C2, C3, C7, and in part C8. Only part of it is built; see finding F1.
- **G3: remove any lym-side grant or workaround that the private `/tmp` and home make needless.** Built by C2 (the `tmpdir` grant and `TMPDIR` in `env.keep`), C4 and C5.
  - The example the entry gives, a `/tmp` grant for MSBuild's worker-node pipe, does not exist at the review base. The base `grants.yaml` has no `/tmp` grant beyond `${lym_temp}`, so nothing is left unremoved.
- **A1 (Option C: change no code until a tenter tag gives a nested start a writable temp dir).** A2 supersedes it. The range holds no code change made before such a tag, so it is satisfied.
- **A2: bump to v0.13.0.** Built by C1: `go.mod:9` and the `go.sum` hashes at v0.13.0. Commit `0ad2f02` and the change description both name the move from v0.12.0 to v0.13.0.

## Per change: what it traces to

- **C1** `go.mod` and `go.sum` move to v0.13.0. Traces to G1 and A2.
- **C2** `internal/tenting/agentpolicy/grants.yaml`: the `private` section, the `nuget-packages` read grant and the new comments, with the `tmpdir` placeholder, its grant and `TMPDIR` in `env.keep` removed. Traces to G2 (fixture sync) and G3.
  - Its data matches tenter's v0.13.0 fixture once comments are stripped (verified with a diff).
- **C3** `agentpolicy_test.go` gains a `private` row. Forced by C2 and G2: without it the fixture-parity test leaves the new section unchecked.
- **C4** `tenting.go`: removes `PlaceholderTmpdir`, `Confinement.TempDir`, `tempDirEnv` and `startTempDir`, and moves `emptyAccountDir` onto `lymtemp.SessionDir`. Traces to G3. The `emptyAccountDir` move is forced by removing `startTempDir`.
- **C5** `paneline.go` and `Argv` stop setting `TMPDIR`. Traces to G3 and is forced by C4.
- **C6** `tenting_test.go` loses the `TempDir` rows and the `tmpdir` expectations. Forced by C4.
- **C7** `agentpolicy_hub_linux_test.go`: comment change, and the nested start's `LoginFile` swapped for the stand-in. Traces to G2, as a test the private `/tmp` broke.
- **C8** `internal/sandboxhub/runner.go` drops `TMPDIR` from `agentPolicyEnvNames`. Forced by C2's `env.keep` change.
- **C9** `internal/shuttleengine` doc comments and error and log messages, in `doc.go`, `tenter.go` and `tentaccount.go`. Forced by C4, since the old text described the removed session `TMPDIR`.
- **C10** `docs/overview.md`, `docs/tenter-network.md` and `pattern/PATTERN-lym-files.md`. Forced by C2 and C4, whose old text is now stale.

No change traces to no decision, and no hunk carries a `Pattern-Departure:` trailer. The diff adds no unrequested scope.

## Findings

**F1**
- **Severity:** BLOCKING. **Class:** design.
- **Location:** `internal/tenting/agentpolicy_hub_linux_test.go:134-135`.
- **Summary:** G2 asks for the call sites the private home breaks to be adapted, but for the nested start's login only the test was adapted.
  - C7 gives the nested start the session's stand-in `.credentials.json` because the private `/tmp` hides the real login file.
  - Production still passes the real login: `internal/shuttleengine/claudeengine/tentconfig.go:82` sets `LoginFile: filepath.Join(confined.LoginDir, credentialsFileName)`, and `forAgent` puts it into `login_file` at `internal/tenting/tenting.go:392`.
  - That file lives under the host home, which the private home hides, and tenter refuses a placeholder that does not resolve: `tenter@v0.13.0/internal/grants/placeholders.go:238-240`.
  - So a code run started from inside a tented session is left unadapted while its test passes.
- **Evidence:** commit `8210e3e` ("fix: nested start in the agent policy test reads the login the session holds"); `agentpolicy_hub_linux_test.go:259` (the real login sits outside every grant); `grants.yaml:74` (`login_file: {kind: file}`).

No other scope findings.

I made no tool calls and created no throwaway repositories.
