```yaml
lens: code-scope
outcome: reported
```

Task: map the diff's changes to the Goal points, code-scope lens.

**Decisions.** The decision record alone is the answer key. Its Scope and Decisions sections are empty, and it has no `Added after Discussion` entries.
- G1: move lym's agent policy to tenter's fixture shape, `login_file` included.
- G2: before each confined start, write a stand-in `${account_dir}/.credentials.json` with no real token and an expiry far ahead.
- G3: run confined sessions on a `CLAUDE_CONFIG_DIR` apart from the unconfined sessions' login.
- G4: update the parity test between lym's policy and tenter's fixture.
- G5: bump `go.mod` and `go.sum` to the tenter release that carries dfd1564.

**Per change**
- C1, `go.mod` and `go.sum` move to tenter v0.8.0 (002-root.diff) → G5. v0.8.0 is commit 4e8bdcdf, and `merge-base --is-ancestor dfd1564 4e8bdcdf` passed in `tenter-LYMHUB/tenter`.
- C2, `internal/tenting/agentpolicy/grants.yaml` (010) → G1: it adds the `login_file` placeholder, the `credential` header line on the `anthropic` route, drops `authorization_tokens`, drops the `account-login` read-only entry, and updates the header comments.
- C3, the `docs/tenter-network.md` block and the `tenternetdoc_test.go` `login_file` assertion (001, 009) → forced by C2: the doc mirrors the policy's route.
- C4, `tenting.Account`, `PlaceholderLoginFile`, `forAgent` filling both placeholders, and `declaredAccount` (011, `tenting.go:110-127`, `:488-503`, `:562-580`) → G1, since lym must fill `login_file` at each start.
  - The refusal of a policy that declares `account_dir` without `login_file` also traces to G1: under G2 an older policy would forward the stand-in token.
- C5, `lymdirs.ClaudeTentConfigDirName` and the new `tentconfig.go` with `confinedLaunch`, `readyTentConfigDir`, `seedClaudeState` and `accountOfConfigDir` (005, 008) → G3.
  - The `.claude.json` seed and the shared-entry links trace to G3 as well: they make the separate config dir usable.
- C6, `writeStandInLogin`, with its `stand-in` tokens and expiry a year ahead (008, `tentconfig.go:137-162`) → G2.
- C7, `Spec.Confined` and `OpenSpec.Confined`, and `Runner.launchConfined` set in `prepareLaunch`, `relaunchForReprompt` and `Open` (006) → G2 and G3. The engine needs to know which starts are confined.
- C8, the confined branches in `Claude.Prepare` and `OpenLaunch` (007) → G2 and G3.
- C9, the claude-engine `TentAccountReader` returning the confined dir plus `LoginFile`; `shuttleengine.TentAccount.LoginFile`; and the `tentConfinement` and `AgentConfinement` signatures (006, 007) → G2 and G3. These cover revival, code-run and other tented starts.
- C10, the `confined` flag on `CarryTranscript` and `CheckResume`, `resumeConfigDir`, and the crashresume wiring (006, 007, 012) → forced by C5: a resume has to follow the moved config dir.
- C11, `addAccountConfigDirs` adding the confined dirs (007, `transcriptread.go`) → forced by C5: transcript and session-holder lookups must find confined sessions.
- C12, `launchedAccount.LoginDir`, `loginDir()`, `renewalAccount`, `LoginFile`, `accountGuardedPaths` and the empty `Remake` in `accountGuardedLinks` (007) → forced by C5: the real login now lives outside the dir the session runs on.
- C13, `claudecli`: `OperatorLaunch.Tent` and the `mayConfine` parameter (003, 006) → forced by C5 and C6.
  - `lym claude run` inside tenter has to run on the confined dir.
  - `lym claude login` inside tenter could not store a real login, and `writeStandInLogin` refuses an account with no OAuth login. So login moves outside tenter as a forced consequence, not unrequested scope.
- C14, the death-cause sentence in `shuttleengine/doc.go` and the other doc comments (`claudeengine/doc.go`, `claudecli/doc.go`, `tenting.go`, `machine.go` help) → forced: the text C2, C5 and C13 made stale.
- C15, test updates: `agentpolicy_hub_linux_test.go` and `tenting_test.go` rows; `tenter_test.go` `TestTentAccount` and the `startTentSession` Confined check; `tentaccount_test.go`; `resume_test.go`; `accountswitch_test.go`; `accountrow_test.go`; the fakes; `smoke_broker_test.go` policy fitting → forced by C2, C4 to C10 and C13.

**Per decision**
- G1 ← C2, C4, with C3 forced.
- G2 ← C6, C7, C8, C9.
- G3 ← C5, C7, C8, C9, with C10 to C13 forced.
- G4 ← C1 and C2. `TestAgentPolicy_MatchesTenterLymAgentTestData` (`internal/tenting/agentpolicy_test.go:35-76`) compares the whole parsed policy against tenter's fixture at the pinned module version. Moving the pin to v0.8.0 and the policy to the fixture's shape is the update, and the test needs no code change. The policy-shaped test `agentpolicy_hub_linux_test.go` was updated (011).
- G5 ← C1.

**Findings:** none.
- Every change traces to a Goal point or is forced by one, and every Goal point has a change that builds it.
- No commit carries a `Pattern-Departure:` trailer; `git log` shows two commits, neither with a trailer.

Outside this lens, for the affected-set lens: `docs/overview.md:850` still says `lym claude login` starts under `lym tenter run`. That edit is forced by C13 and was not made.

Tool calls: none.
