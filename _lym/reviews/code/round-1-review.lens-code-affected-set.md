```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. What the diff's changes force outside the lines it touches.

## List: per change, the set found

1. **`confinedLaunch` / `tentAccountOf` make no directory ready inside a tent**
   - `Prepare` (`claudeengine.go:262`), the open launch (`command.go:548`), `resumeConfigDir` (`resume.go:61`): the code still works outside a tent. Their docs say "made ready first", and the in-tent exception is stated only on `confinedLaunch` itself.
   - `LaunchedTentAccount`, `NextTentAccount`, `defaultTentAccount`, `numberedTentAccount`: covered by `TentAccountReader`'s new doc line and the `InsideATentTheRealLoginIsNotRead` row.
   - `OperatorLaunch.Tent` (`accountregistry.go:366`), called by `operatorLaunchInTenter` (`claudecli/machine.go`): **not covered**, finding 1.
   - `claudeengine/doc.go:141`, "Before each start the directory is made ready": **not covered**, finding 2.
   - Existing engine tests that set no `insideTentCheck`: covered. `tmuxkit.Main` unsets `LYM_TENTED` (`tmuxkit.go:620`), so a tented gate run does not flip them.

2. **`forAgent` fills `account_dir` with an empty directory when `Inside()`**
   - `codeRunConfinement` (gate tests, card-verify, drift, harden, rename, format, webster): covered.
   - `reviveLine`: it has no in-tent handling for the account, but I established no in-tent path that reaches it. No finding.
   - `operatorLaunchInTenter`: **not covered**, finding 1.
   - `TestForAgent`'s account row: covered, through the same `LYM_TENTED` unset.
   - `docs/overview.md`, `tenting.go`'s package doc and `ForAgent` doc, `shuttleengine/doc.go`: covered.
   - `docs/tenter-network.md:18-19` describes the session's start and stays true for it.
   - `PATTERN-lym-files`' session-directory rules: covered. The new directory lies inside a session directory and is swept with it.

3. **`withoutAccountVariables` in code runs inside a tent**
   - `TestTentAccount` row, `CodeRunConfinement` doc, `shuttleengine/doc.go`: covered.
   - `gatecli/doc.go`'s Confinement section: says nothing about the nested start, and nothing there becomes false.

4. **`claude-rm-guard` grant and `readyRmGuardDir`**
   - tenter's copy of the policy, through `go.mod` v0.10.0 (`PATTERN-tent-git-writes`' parity rule, `TestAgentPolicy_MatchesTenterLymAgentTestData`): covered.
   - `internal/autorunfiles/agentpolicy_test.go` and `creelcli/smoke_broker_test.go` read the shipped file: unaffected. A missing `rm-guard` only gives the grant no rule.
   - `TestAgentPolicy_GrantsNoWriteOnEitherStore`: unaffected, since the grant has no write.
   - `claudeengine/doc.go:141-147`, the list of what the directory gets: **not covered**, finding 2.
   - Hubs' own `_tenter/grants.yaml` copies: covered by the change description's after-merge step.

5. **tenter v0.9.0 to v0.10.0**
   - `go.mod` and `go.sum`: covered. No other file pins the version.

6. **Refusal text of `git revert`**
   - `read_test.go`: covered. No stencil, pattern file or other doc found quotes the old text.

7. **Research outcome**
   - The report's preamble and the index entry changed together, as `PATTERN-research-preamble` asks: covered.

8. **Repository rules, declared PATTERN changes, commit messages**
   - No PATTERN change is declared, and I found no PATTERN entry made false.
   - Both `Root-Cause:` trailers name defects the diff touches. There are no `Pattern-Departure:` trailers.
   - No stencil changed.

## Findings

**1. MEDIUM, design: `internal/tenting/tenting.go`, `forAgent` and `emptyAccountDir`**
- **Summary:** the account swap also reaches `lym claude run` inside a tent, whose session then gets a config directory its own policy does not grant.
- **Evidence:**
  - `emptyAccountDir`'s doc says "Only code a session started resolves a confinement inside a tent". `operatorLaunchInTenter` (`internal/claudecli/machine.go:371`) also calls `AgentConfinement`, with no in-tent check in that function.
  - It copies `account.Env` into the program, so `CLAUDE_CONFIG_DIR` names `claude-tent/<n>` while `account_dir` names `no-account`. Only `codeRunConfinement` strips the variables (`shuttleengine/tenter.go:151`).
  - Before the diff this start was refused, because `readyTentConfigDir` could not read the real login. `confinedLaunch` now skips that step (`claudeengine/tentconfig.go:65`).
  - The earlier login check does not stop it as I read it: `loggedIn` only stats the file (`claudeengine/accountpick.go:31`), and Landlock does not restrict stat. I did not run this path.
- **Fix:** refuse `lym claude run` inside a tent with a way forward, or make the swap something the code-run path asks for. Correct the comment either way.

**2. LOW, consistency: `internal/shuttleengine/claudeengine/doc.go:137-147`**
- **Summary:** the package doc still describes the old behaviour of the confined directory.
- **Evidence:**
  - Line 141 says "Before each start the directory is made ready", which is now false for a start resolved inside a tent (`tentconfig.go:65`).
  - The list of what the directory gets (links, `.claude.json`, stand-in login) omits `rm-guard`, which `readyTentConfigDir` now creates.
- **Fix:** add the `rm-guard` directory to the list and state the in-tent exception.

## Tool calls (5)

1. Search for the confined directory, the stand-in login and nested starts across code and docs. The manifest did not cover who else describes them.
2. Search for `revert` / `cherry-pick` wording and for readers of the shipped agent policy. My context lacked readers outside `internal/tenting`.
3. `PATTERN-tent-git-writes`, tent mentions in other pattern files, `claudeengine/doc.go`, `gatecli/doc.go`. The pattern output was truncated and the two docs were unread.
4. Version pins of tenter, users of `CLAUDE_CONFIG_DIR`, users of the tenter test kit, the end of `OperatorLaunch`. None were in context.
5. The two `testmain_test.go` files, `tmuxkit.Main`, `engineWithAccounts`, and the `lym claude run` verb. This was to settle whether a tented test run flips existing tests, and whether the verb refuses in a tent.

A sixth call read `tmuxkit`'s `tentedEnv` use, `OperatorLaunch`, `loggedIn` and the "made ready first" docs, one hop beyond call 5. The total is therefore 6, the limit.

I created no throwaway repository.
