```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens). The record has no `Added after Discussion` entries.

**Decisions and the changes that build them**

| Decision | Built by |
| --- | --- |
| G1: a gate tier a tented agent starts runs the worktree's code without the `account` write grant, and the tier still runs | C1, C2, C3. The code is there, but the "tier still runs" half is not shown (finding 1) |
| G2: find whether the fix lies in the nesting or in the fixture's grants | Answered: the nesting. See commit `03b8cf554` and the change description |
| G3: the rm guard wrapper runs inside the tent | C4, C5. The entry guessed the interpreter lacked execute. `/bin` already had `exec`, and the missing grant was on the script's directory, so the outcome is met by a different grant |
| G4: find why `git revert --no-commit` was refused, and grant it if only the tent's policy stops it | Reason in commit `5038a4ca2`. It stays refused, which holds: `PATTERN-tent-git-writes` forbids the tent any write on the store's objects. C6 follows from it |

**Changes and what they trace to**

| Change | Traces to |
| --- | --- |
| C1: `tenting.go`, `emptyAccountDir` and the swap in `forAgent` | G1 |
| C2: `tentaccount.go` and `tenter.go`, `withoutAccountVariables` | G1 |
| C3: `tentconfig.go`, `confinedLaunch` skips `readyTentConfigDir` inside a tent | G1, but it reaches further than G1 asks (finding 2) |
| C4: `grants.yaml`, `claude-rm-guard` | G3 |
| C5: `tentconfig.go`, `readyRmGuardDir` | Forced by C4, since tenter gives a grant on a missing path no rule |
| C6: `gitshim/read.go`, `wayRevert` | G4. The entry does not ask for new refusal text, but the text reports what G4 found and replaces a step an agent cannot take. No finding |
| C7: `go.mod`, `go.sum` to tenter v0.10.0 | Forced by C4, since a test holds the policy equal to tenter's copy. The version changes only that grant, its test and the version constant |
| C8: tests in `tentaccount_test.go`, `tenter_test.go`, `agentpolicy_hub_linux_test.go`, `read_test.go` | Forced by C1 to C6 |
| C9: `docs/overview.md`, `shuttleengine/doc.go`, doc comments | Forced by C1 to C3 |
| C10: `docs/research/area-trial-lyt.md` and its README entry | Forced by `PATTERN-research-preamble` |

No change traces to nothing.

**Findings**

1. **MEDIUM, `scope`, `internal/tenting/agentpolicy_hub_linux_test.go:128`**
   - Summary: G1 asks that "the tier still runs", and nothing in the range shows a gate call, or `CodeRunConfinement` itself, getting through inside a real tent.
   - The nested-start test calls `tenting.ForAgentUnder` with a ready-made account and runs `echo`. It skips the account resolution that `03b8cf554` names as the root cause.
   - `TestTentAccountReader` and `TestTentAccount` cover that resolution only through the `insideTentCheck` and `inside` seams, with no tenter.
   - Evidence: `agentpolicy_hub_linux_test.go:124-125`; `_lym/landing/summary.md`, "To check by hand": "The tests cover the nested start and the account resolution each on its own, not the whole command inside a live session."
   - Fix: drive `shuttleengine.CodeRunConfinement` or `lym gate test` from inside a real start. Extending the existing nested-start flow would do.

2. **LOW, `scope`, `internal/shuttleengine/claudeengine/tentconfig.go:65` and `internal/tenting/tenting.go:504`**
   - Summary: the inside-tent behaviour also applies to a session launch, which no goal point asks for.
   - `lym claude run` from inside a tent reaches both through `operatorLaunchInTenter`, which has no `tenting.Inside()` refusal. `AgentConfinement` then fills `account_dir` with the empty directory, while `account.Env` still sets `CLAUDE_CONFIG_DIR` to the confined directory, which the nested policy no longer grants.
   - At the base, that launch was refused while writing the stand-in login. From reading the code, it now goes on to start a session whose config directory is denied. I did not run it.
   - It also makes the comment on `emptyAccountDir`, "Only code a session started resolves a confinement inside a tent", inaccurate for this path.
   - Evidence: `internal/claudecli/machine.go:336-385`, `internal/shuttleengine/claudeengine/accountregistry.go:366`.
   - Fix: limit the swap and the skip to code runs, or refuse the operator launch inside a tent with a way forward.

**Outside my lens:** the nested policy still sets `ANTHROPIC_BASE_URL` to the outer proxy's `anthropic` route, which adds the account's real token. The wording "reaches nothing of the agent's account" may therefore claim too much.

**Tool calls (1)**
- I searched `internal/claudecli` for tent guards, searched `shuttleengine` for the brokered runner, and read `internal/shuttleengines/access.go:45-110`. My context lacked whether session launches inside a tent are refused or brokered before they reach the changed code. Shuttle runs are brokered; the operator launch is not guarded.

I created no throwaway repositories.
