```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for everything outside the changed lines that calls, reads or asserts it.

**Per change: what it affects, and whether the diff covers it**

1. **`tenting.Confinement.Check` gains a `readGuarded` argument; `Check.Readable` is new.**
   - Production callers: only `checkStart` (tenter.go:158, through the seam). Covered.
   - Test fakes of the check seam: accountrelaunch_test.go, fixture_test.go, tenter_test.go (4 sites), tentingrestart_test.go and probe_test.go. All updated.
   - Package doc header in tenting.go and the `Check` doc: updated.
2. **`checkFunc` type and `tenterSeams.check`.** Every seam literal is updated.
   - The comment on `tenterSeams.check` (tenter.go:186) still reads "probing the guarded paths". It now also probes the read paths, which `checkFunc` documents. Too small to raise.
3. **`checkStart` now resolves and migrates credentials.** It is reached by `codeRunConfinement` (from `CodeRunConfinement` in hubgeom/coderun.go and gatecli/tenting.go), by `revivalLine` (from `RevivalWrap` in battencli/wire.go, reedcli/cli.go and areacli/inside.go) and by `checkTenterStart`.
   - No call site needed a code change.
   - shuttleengine tests run under `tmuxkit.Main`, which points XDG_CONFIG_HOME and LOCALAPPDATA at a temp directory, so the migration and MkdirAll stay inside it. Covered.
4. **`githubclient.CredentialDir` changes signature from `(string, bool)` to `(string, error)` and now migrates.**
   - Callers: cache.go, `hubgeom.SlackMachine`, `areacli.lymCredentialDir`, `cmd/lym` `installAreaSeams`, `tentcredentials.go`. All updated.
   - Test: `TestCacheDirRedirection_HonoursOverride` updated.
   - PATTERN-agent-addressing background ("slack.json in githubclient's credential directory") is still accurate. Covered.
5. **`areaengine.TokenFile` parameter becomes a credential directory; the token names move to lymdirs.**
   - Callers: gitcredential.go, hub.go `tokenDir`, cmd/lym. Updated.
   - `Geometry.TokenDir` feeds the ruleset grant (ruleset.go:54), `hostInputs` (geometry.go:351) and `prepareStart`'s MkdirAll (start.go:237). All of these now follow the new place. Covered.
   - areacli area_test.go: updated.
   - areaengine/file_test.go:123 still passes `"/c/lym"` as the argument; see N1.
6. **`SlackMachine` puts the token path in the credential directory and keeps lock, presence and peers in the config directory.**
   - Readers of `TokenPath`: slackcli cli.go and wiring.go; slackengine relay.go, arearelay.go, credentials.go, inbound.go and start.go. All read through the geometry, so no change was needed.
   - Tests: hubgeom_test updated. Fixtures in slackcli, creelcli and slackengine build their own paths and are unaffected.
   - slackengine/geometry.go comment: updated. slackcli/area.go's "reaches no credential directory" is still true. Covered.
7. **`slack.json` location doc.** docs/slack-app.md was updated. The research docs (state map, landlock trials) still name `~/.config/lym/credentials.json` and `slack.json`, but they are dated measurement reports, which are exempt.
8. **`ErrNoTentRoute` names `docs/tenter-network.md`.** The file does not exist in the tree. Not covered; see M1.
9. **githubclient's leaf allowlist adds lymdirs, lock and tenting.**
   - Test and its header comment: updated.
   - Through tenting, githubclient now transitively pulls in dotgit, lymcwd, logger, lymtemp, selfexec and shell.
   - PATTERN-cwd-resolution forbids only a *direct* lymcwd import. No pattern lists githubclient's closed set. PATTERN-github-auth's rule ("only in internal/githubclient") still holds. Covered.
10. **New machine-wide directory `lym-credentials` beside the config directory.**
    - lymdirs names it, as PATTERN-lym-files' "named only by lymdirs" requires, and the lock comes from `lock`. Covered.
    - The same entry also places "machine-wide state … a confined session must not reach under the user state dir". Not covered; see B1.
11. **Change description (`_lym/landing/summary.md`) claims about caller behaviour.** Partly wrong; see L1.
12. **Commit messages.** Neither commit has a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed except for B1's departure.
    - Declared PATTERN changes: the directive declares none, so there is nothing to check under that rubric bullet. PATTERN-tent-exits, which the record cites, is not in PATTERN.md.

**Findings**

- **B1** — BLOCKING, design. internal/lymdirs/dirs.go:26-29 (`CredentialDirName`), with standalonestate.go `UserConfigSibling`.
  - Summary: the new credential directory holds machine-wide files a confined session must not reach, but it sits beside the per-user *config* directory. PATTERN-lym-files' declared text places such state under the per-user state directory.
  - The background's "Machine-wide state" section is not updated to name the directory either, and no `Pattern-Departure:` trailer explains the difference.
  - D4 explicitly asks for a sibling of the config directory, so the constraint and the answer key conflict here. Per the prompt the constraint wins.
  - Evidence: PATTERN.md:16; pattern/PATTERN-lym-files.md:3, :66 ("Rule: Placing state that is a fact of the machine … or … state a confined session must not reach: under the per-user lym state directory"), :75.
  - Fix direction: either place the directory under `standalonestate.UserStateDir`, or have the parent rule on the conflict. That makes this decision-shaped, so the handler may reclassify it as `decision`.
- **M1** — MEDIUM, consistency. internal/githubclient/transport.go:910-916 (`tenterNetworkDoc`, `ErrNoTentRoute`).
  - Summary: the refusal's way forward points at `docs/tenter-network.md`, which does not exist in the tree. D5 marks the document "(new)", yet this diff does not add it.
  - Evidence: `ls docs/tenter-network.md` reported "No such file or directory". The only reference anywhere is transport.go.
- **L1** — LOW, consistency. _lym/landing/summary.md:26.
  - Summary: the description lists "the token cache" among callers that "log a warning and continue". `cacheDir` throws the migration error away without logging it.
  - Evidence: internal/githubclient/cache.go:42 `dir, _ := CredentialDir()`; diff 005 lines 297-311.
- **N1** — NIT, consistency. internal/areaengine/file_test.go:123.
  - Summary: the `TokenFile` row still passes `"/c/lym"`, the config directory's shape, as what is now the `credentialDir` parameter. The row reads as if area tokens still live in the config directory.
  - Evidence: file_test.go:123 `areaengine.TokenFile("/c/lym", key)`; areaengine/file.go:204 `func TokenFile(credentialDir, hubKey string)`.

I created no throwaway repositories.

Tool calls:
1. Grepped docs, stencils, patterns and comments for config-directory grants, credential-path mentions and the githubclient doc head. The manifest did not cover docs or patterns outside what the diff touched.
2. Grepped PATTERN-github-auth, PATTERN-leaf-packages and tenting's imports. I needed the pattern text on githubclient's import set, which my context lacked.
3. Ran `go list -deps ./internal/githubclient` to see the transitive imports the tenting import brings in, which my context lacked.
4. Grepped PATTERN-cwd-resolution and the PATTERN-lym-files placement rules, to judge the lymcwd dependency and the directory's placement against the background text.
5. Grepped tests for token file names and `TokenFile(`, to find fixtures outside the diff that still assert old token paths.
