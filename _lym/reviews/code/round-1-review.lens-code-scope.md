```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points.

**Goal points.** The answer key is the decision record alone. The record has no `Added after Discussion` entries and no `## Rulings`.
- G0 (Takes): D4 and D5 whole, the revival path, and the leaf allowlist gaining what the move and the mark need.
- G1: a credential directory beside the config directory, named in lymdirs and resolved in standalonestate.
- G2: the migration under a lock from internal/lock.
- G3: githubclient, hubgeom and areaengine resolve token files in the new directory.
- G4: the read probe in all three checks, with its refusal.
- G5: inside a tent, githubclient calls `LYM_GITHUB_API_URL` with no Authorization, no token read and no gh, and refuses when the variable is unset.

**Per change:**
- C1 `internal/lymdirs/dirs.go`: `CredentialDirName`, `CredentialMigrationLockName`, `SlackTokenFileName`, `AreaTokenDirPrefix`, `AreaTokenFileName` → G1, G2.
- C2 `standalonestate.UserConfigSibling`, with its doc and `TestUserConfigSibling` → G1.
- C3 `githubclient/credentialdir.go` (`CredentialDir`, `migrateCredentials`, `oldPlaceTokenNames`, `migrateTokenFile`, the two errors), the `cache.go` rewire, the doc.go section and `credentialdir_test.go` → G1, G2, G3. The test covers acceptance criterion 1.
- C4 `OldPlaceTokenFiles` and `GHHostsFile` → G4 (D4 asks the checks to probe old-place files and gh's hosts.yml).
- C5 `transport.go` (`APIURLEnv`, `ErrNoTentRoute`, `sendThroughTentRoute`), the `NewWithBaseURL` override, the doc.go "Inside a tent" section and `TestNew_InsideATentUsesThePolicyRoute` → G5. The test covers criterion 3.
- C6 `leaf_enforcement_test.go` allowlist (lymdirs, lock, tenting) → G0.
- C7 `hubgeom.SlackMachine`: token in the credential directory, lock, presence and peers kept in the config directory; plus the test update → G3 and D4.
- C8 `areaengine.TokenFile` now uses the lymdirs constants under the credential directory → G3.
- C9 areacli `places.credentialDir`, `tokenDir`, `lymCredentialDir`, `gitcredential.go`, the doc.go line and the `area_test.go` path updates → G3. The record's Exports names `places.tokenDir`.
- C10 `cmd/lym/main.go` `installAreaSeams` → forced by C3's `CredentialDir` signature change and C8's move of the area token.
- C11 `slackengine/geometry.go`: `TokenFileName` aliases the lymdirs constant, and the comment is updated → forced by C1 and C7.
- C12 `tenting`: the `readprobe.go` targets and parser, the `probeScript` read branch, `Check.Readable`, the `Confinement.Check` signature and `TestConfinement_CheckProbesReads` → G4.
- C13 `shuttleengine`: `tentcredentials.go`, `checkStart` and `checkFunc` in `tenter.go`, and `TestCheckStart_RefusesATentThatCanReadCredentials` → G4 and G0's revival path. The test covers criterion 2.
- C14 shuttleengine test seam signature edits (accountrelaunch, fixture, tenter, tentingrestart tests) → forced by C13.
- C15 `docs/slack-app.md`: names the new place of `slack.json` → D4 ("`docs/slack-app.md` names the new place").

**Per goal point:**
- G0: C6, C13 (revival through `revivalLine` → `checkStart`), plus D4 and D5 as listed below.
- G1: C1, C2, C3.
- G2: C1, C3.
- G3: C3, C7, C8, C9.
- G4: C4, C12, C13.
- G5: C5.
- D4 parts: the Slack lock, presence and peers stay put (C7); `docs/slack-app.md` (C15); the area grant from open risk 4 follows through `places.tokenDir` into `Geometry.TokenDir` (C9), since the `ruleset.go` grant reads `geom.TokenDir`.
- D5 parts: C5. The `docs/tenter-network.md` that the refusal names, marked "(new)" in D5, is absent from this tree. It exists on another branch (commit c9dc0a4cc, "Add the starting tenter network section"), so a sibling part delivers it. This entry's Delivers list does not include writing that doc, so this lens raises no scope finding.

**Findings:** none. Every change traces to a goal point or is forced by one that does, no commit carries a `Pattern-Departure:` trailer, and every goal point is built.

No throwaway repositories created.

Tool calls:
1. `git log --all -- docs/tenter-network.md` and `git grep` at the base: to see whether the doc D5 names is owed by this part. My context showed only that it is absent from this tree.
