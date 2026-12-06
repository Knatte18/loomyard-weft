```yaml
lens: code-scope
outcome: reported
```

Task: check that every part of the diff traces to a goal point of the decision record, and that every goal point has a change that builds it.

**Decisions.** These are the goal points under `## Goal` in `_lym/discussion/decision-record.md`. The record has no `Added after Discussion` entries.
- **G1:** the farm starts only when the operator runs the setup script by hand, and nothing lym writes starts it at boot or logon.
- **G2:** there is one script, the one `lym gate farm pair` writes. It registers no scheduled task, and the "run again at every logon" step and its header lines are gone.
- **G3:** each run unregisters every scheduled task an earlier lym farm setup registered (`lymfarm SSH`, and any task whose action runs `lymfarm-setup.cmd`), and says which ones it removed.
- **G4:** `docs/gate-farm.md` says the farm runs only while the keeper window is open, and that a reboot leaves it down until the script runs again.

**Changes, each traced to a decision:**
- **C1:** the old step 9 is removed (`Register-ScheduledTask`, the `-AtLogOn` trigger, the `auto` argument), along with the header `rem` line "registers itself to run again at every logon" (`internal/gatecli/farmssh.go:210-211,255-257`). Traces to G1 and G2.
- **C2:** the new step 9 unregisters the earlier tasks and prints each one removed, or prints that there was none. A `{script}` placeholder is filled from `lymdirs.FarmSetupScriptName` (`farmssh.go:185,255-257,268`). Traces to G3.
- **C3:** the `if /i not "%~1"=="auto"` guard is dropped and `pause` now always runs (`farmssh.go:261`). Forced by C1: only the logon task passed `auto`.
- **C4:** the step 6 comment and the closing `Ready` line now say the farm runs only while the window is open (`farmssh.go:242,260`). Traces to G1, and is forced by C1 because the old wording promised the next logon.
- **C5:** the doc comments of `farmSetupTitle` and `farmSetupScript`, `farmdoc.go:36-38`, the help text at `pair.go:132-133`, and the printed instructions at `pair.go:284-285`. Forced by C1 and C2: each of these described the logon task.
- **C6:** `docs/gate-farm.md` lines 54-55 and 59-61. Traces to G4, and the bullet that replaces the logon-task bullet traces to G3.
- **C7:** new assertions in `TestRenderFarmSetupScript` (`internal/gatecli/farm_test.go:539,552-564`). Forced by C1 and C2, as their test.
- **C8:** `TestFarmPair` now runs the root-destination refusal through `isolatedSSH` (`internal/gatecli/pair_integration_linux_test.go:476-477`, commit b12117cd5). Traces to no decision, is not forced by any traced change, and has no `Pattern-Departure:` trailer.

**Decisions, each with the changes that build it:**
- G1: C1 and C4.
- G2: C1 and C3.
- G3: C2, with the docs in C6.
- G4: C6.

Every decision has at least one change that builds it.

**Findings**

1. **LOW, class `scope`, at `internal/gatecli/pair_integration_linux_test.go:476-477`.**
   - **Summary:** commit b12117cd5 makes the root-destination refusal in `TestFarmPair` resolve `ssh -G` under an isolated, empty ssh config. That is a test-hermeticity fix no goal point asks for, and nothing else in this diff forces it.
   - **Evidence:** the diff never touches the code path that resolves the destination and refuses root. The refusal runs `ssh -G` at `internal/gatecli/farmssh.go:94-104` and is described at `internal/gatecli/farmdoc.go:14`, and neither changed. The commit message (b12117cd5) carries only a subject line, with no trailer and no reason tied to this task. The decision record's `## Goal` names only the setup script and `docs/gate-farm.md`.
   - **Fix:** either move the commit to a task of its own, or have the parent rule it in. If the gate on this machine could not pass without it, the change description should say so and name it as a fix to an existing test.

No throwaway repositories were created.

Tool calls:
- One grep in `internal/gatecli/*.go` for the root-destination check and its use of `ssh -G`. My context did not show how pair resolves the destination, which I needed to judge whether any traced change forces C8.
