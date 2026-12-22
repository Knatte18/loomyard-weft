```yaml
lens: code-affected-set
outcome: reported
```

Task: lens code-affected-set, finding what the diff's changes force outside the lines they touch.

**Set per change**

| Change | Set found | Covered |
|---|---|---|
| `CheckResume` and `CarryTranscript` lose `confined`; `Launch`, `Spec`, `OpenSpec`, `RunState` and `SessionSignal` lose fields | Both engines, `internal/testkit/shuttlefake`, the fakes in `internal/shuttleengine` | Yes. Every changed package builds, and `go vet` with tags tier1, tier2 and integration is clean. |
| `SetRevival` takes `func(string) string`; new `shuttleengine.Revival` | `internal/battencli/wire.go:1382`, `internal/reedcli/cli.go:131`, `internal/reedengine/lock.go`, `docs/overview.md:840-842`, sole-parsers entry | Callers and docs yes. Tests no, finding 1. |
| `shuttle.tenting` retired | `ConfigSpec`, template, configreg test, local, worktree and base load rules, config-layers entry | Yes. `shuttle` classifies no key `machine`, so its machine file is never read and the "any layer" claim holds. |
| No `confinement` key left that a sandbox may write | `configengine` docs, config-layers entry, `internal/sandboxhub` rule, help and package doc | `configengine` and the entry yes. `sandboxhub` no, finding 2. |
| creel judges every receiver untented | `creelengine/doc.go`, `tenting.go`, `docs/overview.md:1220-1224`, agent-addressing and tent-exits entries, refusal text | Behaviour yes. One stated reason is stale, finding 3. |
| No start sets `LYM_TENTED`, `LYM_CODE_STORE` or `LYM_GITHUB_API_URL` | `internal/tenting`, `githubclient`, `fabriccli`, tent-exits entry | Readers are kept on purpose. Descriptions no, finding 4. |
| Dobby policy watch, budget relay, login renewal and creel restart removed | `logins.go`, `loop.go`, daemon-wakeups entry, docs | Yes. No leftover description found. |
| Bar and hub-view switch removed | Format tests, call counts, tmux recordings, `docs/hub-view.md`, specs | Yes, in what I read. |
| `ProgramPaths`, `OldPlaceTokenFiles`, `GHHostsFile`, `InstallTenter`, `ApproveTenter`, `KernelEnforces` and other exports removed | All callers | Yes, by the build and vet. |
| PATTERN entries edited | Every test named by agent-addressing and tent-exits, and `TestSocket_TentedPeer` from gate-farm | All exist. |
| Stencil and example texts now naming `lym peer approve` | `internal/stopclass/actions.go`, `internal/boardengine`; relayengine fixtures still quote `lym tenter approve` | Yes. That verb still exists, so the fixtures stay valid. |
| Commit messages | Removed test functions against the `Loosened-Check:` trailers | Every removed test function has a trailer. One reason is wrong, finding 1. |

**Findings**

1. **MEDIUM, consistency.** `internal/shuttleengine/revival.go:10`
   - **Summary:** No test covers `Revival`, though it carries the surviving rule that the wrap goes before the filter runs.
   - **Evidence:** The only uses are `internal/battencli/wire.go:1382` and `internal/reedcli/cli.go:131`.
     At the base, row `TheFilterReadsTheLineInsideTheStoredWrap` of `TestRevivalLine` (`internal/shuttleengine/tenter_test.go:401`) held that order.
     `TestUnwrap` and `TestRevivalFilter` each test one half.
     Swapping the two calls, or dropping `Unwrap`, would pass every test, and an older build's strand would then revive in a tent or with broken quoting.
   - **Trailer:** Commit a623dc346 gives "removed — no launch is wrapped in tenter" for `TestRevivalLine`, which does not cover this row.
   - **Fix:** Add one tier 0 table test of `Revival`: a wrapped line with a quoted `--remote-control` argument, and an unwrapped line.

2. **LOW, consistency.** `internal/sandboxhub/configrules.go:81`
   - **Summary:** The sandbox's confinement rule can no longer apply, yet the help text and package doc still state it.
   - **Evidence:** `creel.tented_slack_daily_bytes` (`internal/creelconfig/config.go:59`) is the only key of the category left.
     `judgeConfigWrite` refuses the whole `creel` module before `judgeKey` runs.
     So `ruleConfinement`, the branch at line 143 and `confinesMost` (line 218) are unreachable through any registered module.
     `configRules` at line 88 and `internal/sandboxhub/doc.go:36` still announce "on, above any partial state, above off", which described the removed switch.
     The commit's own `TestJudge` trailer says "no key a sandbox may write is of the confinement category".
   - **Fix:** Delete the rule, its branch, `confinesMost` and the doc line.
     `ruleCategory` then refuses such a key, since its category is not none.

3. **LOW, consistency.** `internal/creelengine/doc.go:86`
   - **Summary:** The reason given for the orch exception no longer sets an orch apart.
   - **Evidence:** The line says "since the orch runs unconfined by design".
     `internal/creelengine/tenting.go:191` and `pattern/PATTERN-agent-addressing.md:41` say the same.
     Every session now runs unconfined, so the reason would exempt every strand.
     The reason that still holds is already at `tenting.go:191`: "a tented run agent asks and answers it".
   - **Fix:** Drop the "unconfined by design" clause at all three sites and keep the ask-and-answer reason.

4. **LOW, consistency.** `internal/tenting/tenting.go:20`
   - **Summary:** The docs of the tent marks describe a setter that no longer exists.
   - **Evidence:** `InsideEnv` is "the environment variable a process inside a tent carries", and `codestore.go:12` says `CodeStoreEnv` names the store "of an agent session started inside tenter".
     No production code sets either variable now; `internal/hubview/actions.go:64-65` only strips them.
     A program started by `lym tenter run` by hand carries neither unless its policy sets it, so `Inside()` answers false there.
     Only a session an older build started still carries them.
   - **Fix:** Say in both comments that an older build's session start set the variable and that lym sets it no longer.

Outside my lens: the change description does not name the unrun tests the rubric lists.

**Tool calls**
1. README section and a grep for removed names and terms: my context lacked the README body, and its leftover search covered other words.
2. Existence of the tests the PATTERN entries name, the daemon-wakeups list and dobby leftovers: the manifest had not checked them.
3. `internal/creelengine/tenting.go`, its package doc and two spans of `docs/overview.md`: my context held only a summary of them.
4. Build and tagged vet of the changed packages, and the list of removed exported functions: nothing had been compiled yet.
5. Callers and tests of `Revival`, the base `TestRevivalLine`, sandboxhub's doc, and who sets the tent variables: my earlier grep missed in-package callers.

I created no throwaway repository.
