```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens over the test-cut-reed decision record, as one fork reviewer.

Paths traced, per decision:

- D2 → `tmuxrec` replay (the acceptance check on call sequences): it reaches `AddStrand`, `RemoveStrand`, `Status`, `ListServerPanes` and `PasteSubmit` over four scenarios (`session-ends`, `session-not-started`, `session-paste`, `session-start-stop`). **Breaks**: no scenario reaches a server rebirth, so the generation classification is never replayed. Its callers are `generation.go:249` and `lifecycle.go:723`. Nothing in the replay reaches reedcli either.
- D2 → `pruneWindowGroups` callers (`strand.go:522`, `resume.go:93`, `replace.go:83`): **survives** if the extraction keeps the call sites. Resume and replace are outside the replay.
- D2 → `strandWindowTargetFor` callers (`attach.go:80`, `paneoptions.go:96`, `windowtarget.go:100,105`): **survives**. Attach and paneoptions sequences are outside the replay.
- D2 → `statusFormatPinArgvs` and `shellOptionArgvs` callers (`bindings.go:292`, `windowsize.go:84,115`): **survives**, since they are pure already.
- D4/D6 → `deferHubRelease` (`internal/reedcli/smoke_test.go:493-542`) calls `os.Chdir` in cleanup. It is used by the smokes D6 folds into `cli_integration_test.go`. **Breaks**: see finding 3.
- D6 tier1 window flow → the process-global state of the files it replaces: the pause gate in `TestEndPairProcesses` and `t.Setenv` in the OOM test. **Breaks**: see finding 4.
- D7 → the retiring mark's reset path: `removeCmd` clears the mark when the spawn fails (`removedetach_test.go:86-98`). **Breaks**: see finding 2.
- D7 → up's recovery after `reed.json` is removed (`smoke_lifecycle_test.go:138-181`): **breaks**. No reedengine test removes the state file; see finding 1.
- D7 → the up refusal for a name tmux would rewrite: the engine row `server_test.go:493` `RefusesARewrittenSessionName` asserts the error text. Nothing pins the "no stray session, prime session kept" end state from `smoke_lifecycle_test.go:369-381`. **Partly survives**.
- Scope → outside citations of reed tests: `cwdmutation_test.go:32,50`, `tiersleep_test.go:20`, `webstercli/cli_tmux_test.go:4`. The dated `docs/research` reports are exempt. The `pattern/` files cite only creelcli tests. **Survives**: Scope already names every live citation.

Findings:

1. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md` D7, the "re-checks a rule a lower package tests" bullet. D7 deletes `TestSmokeSessionReconcile` as a lower-package re-check, but its subtest `UpSurvivesAScrubbedStateFileWhileTheSessionIsUp` pins a recovery path no reedengine test drives. That path guards a past wedge where up and resume fail on every later call. Evidence: `internal/reedcli/smoke_lifecycle_test.go:127-181`. A grep for a state-file removal across `internal/reedengine/*_integration_test.go` returns nothing.

2. **MEDIUM, design.** Location: decision-record D7. D7 deletes "the rule cases of `TestRemoveDetach` … which reedengine tests". Those cases are reedcli's own sequence in `removeCmd` over `c.spawnRemove`: mark retiring, then spawn, then clear the mark when the spawn fails. reedengine has no such step, so the reset path loses its only test. Evidence: `internal/reedcli/removedetach_test.go:59-64,81-98`.

3. **MEDIUM, design.** Location: decision-record D6 item 1 and the Constraints cwd-mutation bullet. Folding `TestSmokeColdStart`, `TestSmokeAttach` and `TestSmokeTeardown` into `cli_integration_test.go` brings `deferHubRelease` into a cwd-guard subject file. That file uses no `deferHubRelease` today, and `deferHubRelease` calls `os.Chdir` in cleanup. The per-file guard cannot see a chdir inside a rig helper, so the allowlist reason "migrated onto the clihelp.ExecuteIn seam" becomes false and the guard passes anyway. The record says only that the flow "keeps that seam". Evidence: `internal/reedcli/smoke_test.go:493-542`; `deferHubRelease` counts in `smoke_coldstart_test.go` (2), `smoke_warmpath_test.go` (1), `smoke_teardown_test.go` (2) and `cli_integration_test.go` (0); `cmd/lym/cwdmutation_test.go:1-4,32`.

4. **MEDIUM, design.** Location: decision-record D6, the tier1 window flow bullet. The flow absorbs tests that set process-global state: `TestEndPairProcesses` installs a process-global pause gate and is not parallel, and the OOM test calls `t.Setenv` and is not parallel. D6 says nothing about running these serially, while D5 does for reedengine. A `t.Setenv` under a parallel parent panics, and the pause gate would leak into sibling subtests. Evidence: `internal/reedcli/endpairprocesses_integration_test.go:23-24,35`; `internal/reedcli/oomnotice_integration_test.go:85-88`.

5. **MEDIUM, design.** Location: decision-record D2, its last line, and the acceptance criterion on unchanged tmux call sequences. The named `tmuxrec` replay drives only the shuttle start, stop and paste path and the status path. It never reaches the generation classification under a rebirth, the attach or pane-option window target, resume's prune, or any reedcli verb. So it cannot show that the extracted verbs keep their sequences once D5 deletes the tests that pin them. Evidence: `internal/testkit/tmuxrec/scenarios_test.go:38-60,106-185`, the four `testdata` names, `internal/reedengine/generation.go:249`, `internal/reedengine/lifecycle.go:723`.

Tool calls:
- Grepped outside citations of reed test files, and `gate.yaml` budget entries: the context had only `cmd/lym` and `webstercli`.
- Grepped `pattern/`, docs and `internal` for reed test names, and shuttle's reed calls: needed to know what the `tmuxrec` runner reaches.
- Grepped the production callers of D2's candidate functions: needed the paths reaching each extracted decision.
- Read the cwd-mutation guard's rule and counted chdir use in reedcli: the context had only its allowlist line.
- Listed the chdir sites and functions of `smoke_test.go`: needed which rig helper mutates cwd.
- Read `deferHubRelease` and its use and `t.Parallel` in the folded smokes: needed to confirm the fold brings a chdir into the guarded file.

No throwaway repository created.
