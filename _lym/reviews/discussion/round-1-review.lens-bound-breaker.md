```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked the record's claims and bounds and broke 10 of them.

**Claims attacked**
- D2: "decisions proven only through tmux": partly broken. `highestWindow`, `findSessionWindow`, `strandWindowTarget`, `shellOptionArgvs` and `statusFormatPinArgvs` already appear in test files. `planShellWindowFix`, `markedStrandsWindow` and `pruneWindowGroups` already take read values and have no test. This is a minor point and not filed.
- D2/AC: "`tmuxrec`'s replay shows the tmux call sequences are unchanged": broken (F1).
- D3: "`tentedRefusal`, `tentedRemoveRefusal` and `tentedRefusedVerbs` have no reedcli test": held. No test file references them.
- D4: the server-sharing bounds keep each subtest proving what it proved: broken (F4).
- D4: "a support file a tier1 test calls registers no tmux key": held as stated.
- D5: process-global state goes into one serial test per family: held for reedengine.
- D6: "`TestSmokeCrashRecovery` folds in when it needs no LLM": broken (F5).
- D6: the tier1 window flow runs over a hub with no tmux: held. The entersession, endpairprocesses, oomnotice and placewindow files are tier1 today and need no tmux. Process-global state is broken (F6).
- D7: "`TestSmokeSessionReconcile` re-checks a rule reedengine tests": broken (F2).
- D7: "the rule cases of `TestRemoveDetach`, which reedengine tests": broken (F3).
- D7: "`TestSmokeUpRefusesAWorktreeNameTmuxWouldRewrite`, which reedengine tests": partly holds. The refusal is covered and the kept critical list misses it (F7).
- D7: "`TestSmokeRemoveLastStrandThenAddRunsTheNewCommand` is covered by the sole-strand subtest": broken (F8).
- D7: the critical list is complete: broken (F2, F7).
- D8: "the before figures are each package's `latest`, read on 2026-12-19": broken (F9).
- D8: "the proof that a figure is that run's is `latest.measured` inside the run's `tier_runs`, on the same host": partly holds (F10).
- Constraint: "`lifecycle.go` is on the ratchet at 1063 lines": held. `wc -l` gives 1063.
- D6: the CLI flow keeps `cli_integration_test.go`, which `cwdmutation_test.go` and the webstercli comment cite: held.

**Findings**

F1. BLOCKING, design. Location: decision-record.md, Acceptance criteria bullet on unchanged call sequences, and D2.
- The `tmuxrec` replay cannot show that the call sequences of D2's and D3's extracted decisions are unchanged.
- The four recordings in `internal/testkit/tmuxrec/testdata/` cover the session start, stop, ends, not-started and paste paths. Each holds only `new-session`, `new-window`, `split-window`, `kill-pane`, `set-option` and `show-options`.
- None holds a `kill-server` or a server rebirth, so the generation classification of `classifyRecordedSessionLocked` (`generation.go:249` and `lifecycle.go:723`) is never reached.
- Nor do they reach the shell-window fix, the strand-window target, revival, or any reedcli placement, retile or title verb.
- Counterexample: an extraction that adds a probe before the generation read keeps every recorded scenario green.
- D5 meanwhile deletes the real-tmux and `fakeTmux` tests that pinned those sequences.
- Evidence: `internal/testkit/tmuxrec/scenarios_test.go:106-185` (the scenarios drive `Runner.StartSession`, `Status`, `ListServerPanes` and `PasteSubmit`); per-command counts over `testdata/*.json`.
- Fix: name, for each extracted verb, the kept test that pins its call sequence, such as D5's tier0 per-verb-family `fakeTmux` test or a kept tier2 subtest. Narrow the `tmuxrec` criterion to the verbs its scenarios reach.

F2. BLOCKING, design. Location: decision-record.md D7, the `TestSmokeSessionReconcile` deletion.
- The "reedengine tests it" ground is false for the subtest `UpSurvivesAScrubbedStateFileWhileTheSessionIsUp`.
- A grep of reedengine's tests for a removed `reed.json` or a lost state file finds no test.
- The fault it pins is a wedged worktree: "up and resume fail on every later call with `split Selvage pane: exit status 1: no space for new pane`". That is a past fault that corrupts run state, so it is critical by the test-economy rule. D7's critical list omits it.
- `ForeignPaneIsReapedByUpAndNeverAdoptedByAdd`, the adoption bug checked by pid, has only partial engine cover: `TestLaunchStrandLocked_ReapsUntrackedPanesBeforeChoosingASplitTarget` and `TestNewReapPolicy_ThreeQuestionsAssertedIndependently`.
- Evidence: `internal/reedcli/smoke_lifecycle_test.go:127-181` and `:88-125`; the grep shows no state-removal test under `internal/reedengine/*_integration_test.go`.
- Fix: keep the scrubbed-state recovery as a subtest of D6's recovery flow and add it to D7's critical list. Check the foreign-pane case against the engine reap tests before deleting it.

F3. MEDIUM, design. Location: decision-record.md D7, "the rule cases of `TestRemoveDetach` … which reedengine tests".
- Every row of `TestRemoveDetach` pins reedcli's own sequence: resolve, mark retiring, spawn, and clear the mark on a failed spawn, with the clear error named.
- `spawnRemove` is a reedcli seam, so no reedengine test can cover that ordering. The rows are tier0 and cheap.
- Evidence: `internal/reedcli/removedetach_test.go:59-129`.
- Fix: keep `TestRemoveDetach`'s rows, which D6's "existing tables stay" already admits, and drop it from D7's lower-package list.

F4. MEDIUM, design. Location: decision-record.md D4, the server-sharing bounds.
- The test for taking `tmuxkit.PackageServer` is: names its own sessions, kills no server, and asserts nothing about the whole session or client set.
- That test lets through a subtest that changes server-wide tmux state.
- Counterexample: the D5 family-3 bindings and mouse subtests, and the family-4 server-config pins. Each names its own session and kills nothing. But key bindings and `-g` options are server-global in tmux, so a parallel sibling's attach or bindings subtest on the same server reads them.
- The record also states no pin for that tmux behaviour.
- Evidence: decision-record.md D4 bullets 1-4; D5 families 3 and 4 list bindings, the mouse and tmux.conf boot, and the server config pins.
- Fix: add a bound that a subtest which sets a global option, binds a key, sets a hook or sources a config takes its own key. Pin the global-scope fact to the tmux manual's key-binding and option-scope sections.

F5. MEDIUM, design. Location: decision-record.md D6 recovery flow, "`TestSmokeCrashRecovery` folds in here when it needs no LLM".
- This leaves for later a fact the code already answers.
- The test imports no `llmkit` and starts no LLM. It is tier3 only by its `tiergate.Require(t, 3)`.
- It launches `pwsh -NoExit -Command Write-Host ready`, so on a Linux host without `pwsh` the strand pane dies at once. The "after resume live = true" assertion then depends on a binary the record never names.
- Evidence: `internal/reedcli/smoke_resume_test.go:88-190`, at line 89 (tier) and line 106 (the pwsh command).
- Fix: state that it needs no LLM and fold it into the tier2 recovery flow with a portable launch command, or delete it as covered by "resume after the server is killed". Record which.

F6. MEDIUM, design. Location: decision-record.md D6, the tier1 window flow.
- The flow folds files that touch process-global state, and D6 says nothing about how they run.
- `TestReportPaneOOMKills_…` calls `t.Setenv(agentname.StrandNameEnv, "")`.
- `TestEndPairProcesses` installs a process-global `pauserecord` gate.
- So one parallel flow with parallel subtests breaks, and `t.Setenv` panics under `t.Parallel`. D5's serial-test rule binds reedengine only.
- Evidence: `internal/reedcli/oomnotice_integration_test.go:85-88`; `internal/reedcli/endpairprocesses_integration_test.go:20-35`.
- Fix: carry D5's rule into D6. Subtests that set process-global state go into one serial reedcli test that names that state.

F7. MEDIUM, design. Location: decision-record.md D7, the `TestSmokeUpRefusesAWorktreeNameTmuxWouldRewrite` deletion and the critical list.
- Its load-bearing assertion is that no session exists under the rewritten name and that the prime worktree's session survives.
- That is a fault which corrupts another worktree's session, critical by D7's own definition, yet the critical list leaves it out.
- The engine's cover, the row `RefusesARewrittenSessionName` of `TestWithOpLock_ToldGeometry`, asserts only the error text.
- Evidence: `internal/reedcli/smoke_lifecycle_test.go:297-383`; `internal/reedengine/server_test.go:493-499`.
- Fix: list the session-name rewrite in D7's critical list. Either keep a row that asserts nothing reaches tmux before the refusal, or state why the withOpLock-time refusal and the kept contract test together hold it.

F8. LOW, design. Location: decision-record.md D7, the `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand` deletion.
- The covering engine test, `TestRemoveStrand_SoleStrandEmptiesSessionSucceeds`, adds its strand before the remove and asserts only that the session and Selvage survive.
- The "then add runs the new command and stays live across the next reconciling verb" half is covered by nothing.
- Evidence: `internal/reedengine/contract_integration_test.go:570-683` (`AddStrand` at about line 640, before the remove at line 650); `internal/reedcli/smoke_lifecycle_windows_test.go:17-30`.
- Fix: make D5's sole-strand subtest add a strand after the removal and assert it is live after a reconciling verb.

F9. LOW, consistency. Location: decision-record.md D8, the before table.
- `latest` moves with every run, so the table is not reproducible.
- `lym gate report` now gives reedcli tier2 `processes` 1035, measured 2026-12-19T15:29 on septim. The table says 1036.
- `latest` also comes from whatever tree ran last, not the merge base the test lines use.
- Evidence: the `lym gate report` `package_costs` row for reedcli at tier 2.
- Fix: record each before figure with its `measured` timestamp and host, or take the before figures from one uncached run at the merge base.

F10. LOW, consistency. Location: decision-record.md D8, the "same host" proof.
- The before `latest` values come from mixed hosts: reedengine tier1 on neve; reedengine tier2 and reedcli tier1 and tier2 on septim.
- The after proof requires the same host only within the after run.
- Counts do not depend on the machine, so the comparison holds, but the host clause pins nothing.
- Evidence: the `lym gate report` `package_costs` rows for reedengine and reedcli.
- Fix: drop the host clause or state both runs' hosts.

**Tool calls**
1. Grepped the tented-refusal tests, the D2/D3 symbols' definitions and test references, the line counts, and shuttle's reed calls. The manifest did not cover D3's "no test" claim or D2's symbols.
2. Grepped `modeFrom`, the callers of the D2 functions, and the tmux commands each `tmuxrec` recording holds. This checked how far the replay reaches, which the manifest only gave as file names.

No throwaway repository created.
