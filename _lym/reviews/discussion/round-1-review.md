---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D2
    summary: "The acceptance check for unchanged tmux call sequences, the tmuxrec replay, reaches only the shuttle session start, stop, paste, status and pane-listing path, so it cannot show that the other D2 extractions keep their sequences once D5 deletes the tests that pin them."
    fix: "In D2, replace the closing claim that the call sequences are kept by the tmuxrec replay with a per-extraction statement: for each D2 candidate (planShellWindowFix and its window lookups, pruneWindowGroups, the strand-window target, the generation classification, the dead-holder name reclaim, shellOptionArgvs and statusFormatPinArgvs), name the kept test that pins its tmux calls. That is either D5's tier0 per-verb-family fakeTmux test, kept with its call assertions for that verb, or a kept tier2 subtest that asserts the calls. In D5, widen 'Those that pin a tmux call sequence, such as paste-submit's single invocation, fold into one tier0 test per verb family' so it covers every verb whose decision D2 extracts. In the acceptance criterion '- The tmux call sequences are unchanged: ...', narrow the tmuxrec clause to the session start, stop, paste and status path its four scenarios reach, and add that each D2 extraction's sequence test named in D2 passes unchanged across the extraction. Evidence: internal/testkit/tmuxrec/scenarios_test.go:106-185 drives Runner.StartSession, Reed.Status, Reed.ListServerPanes and Reed.PasteSubmit only, and testdata holds session-ends, session-not-started, session-paste and session-start-stop, none with a server rebirth."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D7
    summary: "D7 deletes TestSmokeSessionReconcile as a re-check of reedengine rules, but no reedengine test drives its scrubbed-state recovery: a reed.json removed under a live session once wedged the worktree, so up and resume failed on every later call. That fault corrupts run state, so the test-economy rule counts it as critical."
    fix: "In D7, take TestSmokeSessionReconcile out of the 'it re-checks a rule a lower package tests' bullet. In D6's Recovery list, add the case 'up after reed.json is removed while the session is up rebuilds Selvage under a new pane id, keeps the record-bound strand panes alive, and the next add succeeds', taken from the subtest UpSurvivesAScrubbedStateFileWhileTheSessionIsUp (internal/reedcli/smoke_lifecycle_test.go:127-181). Add it to D7's list of critical faults. For the test's other subtests, state where each goes: ForeignPaneIsReapedByUpAndNeverAdoptedByAdd goes into the CLI lifecycle flow, or is deleted naming the engine test that asserts the foreign pane's pid is gone after an add. The candidates read are TestLaunchStrandLocked_ReapsUntrackedPanesBeforeChoosingASplitTarget (internal/reedengine/spawn_integration_test.go:36) and TestNewReapPolicy_ThreeQuestionsAssertedIndependently (internal/reedengine/selvagepane_test.go:61). Whether either asserts the pid is unverified: their bodies were not read. StrandPaneSpawnsAtToldAnchorNotProcessCwd, IfAbsentReopenIsIdempotent and RemoveByNameDetachedFromInsideStrand each fold into the CLI lifecycle flow, which already lists add --if-absent and remove detached. Unverified: that the folded subtests still fail once the code they cover breaks."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D7
    summary: "D7 deletes the rule cases of TestRemoveDetach as rules reedengine tests, but the rows pin reedcli's own remove --detach order (mark retiring, spawn, clear the mark when the spawn fails, name a failed clear) over reedcli's spawnRemove seam, and D6 keeps 'the existing tables'."
    fix: "In D7's lower-package bullet, change 'the rule cases of `TestRemoveDetach` and `TestStatus_ReportsRetiringPerStrand`, which reedengine tests' so that it names only TestStatus_ReportsRetiringPerStrand, whose retiring key D6's CLI lifecycle flow asserts. State that TestRemoveDetach stays as a reedcli tier0 table under D6's tier0 bullet, together with the fakeStrandOps fixture it needs. In D4's list of per-file rigs that fold or go, note that fakeStrandOps folds into the reedcli rig and is not deleted. Evidence: internal/reedcli/removedetach_test.go:59-63 and :81-98; the spawn is c.spawnRemove, a reedcli field."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D6
    summary: "D6's tier1 window flow and tier2 recovery flow absorb tests that set process-global state, and only D5 has the rule that such subtests go into one serial test naming the state. The state is t.Setenv of the strand-name env, PATH and the run-process env, a process-global pauserecord gate, and t.Chdir."
    fix: "Add to D6 a paragraph matching D5's: 'A reedcli flow test calls t.Parallel and runs its subtests in parallel. The subtests that set process-global state go into one serial test of their flow, which names that state in a comment: t.Setenv of agentname.StrandNameEnv (oomnotice_integration_test.go:88), of PATH and pauserecord.RunProcessEnv (placewindowchild_integration_test.go:323,350), the pauserecord.InstallGate of TestEndPairProcesses (endpairprocesses_integration_test.go:35), and t.Chdir (smoke_resume_test.go:95).' Name it in the acceptance criterion on reedcli's tests too: '... the D6 flows at tier1 and tier2, their serial process-global tests, ...'."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D6
    summary: "D6 folds TestSmokeColdStart, TestSmokeAttach and TestSmokeTeardown into internal/reedcli/cli_integration_test.go. They call deferHubRelease, whose cleanup calls os.Chdir (internal/reedcli/smoke_test.go:493-542), so the cwd-mutation allowlist entry's reason, that the file uses the clihelp.ExecuteIn seam, turns false while the per-file guard does not see the helper's chdir."
    fix: "In D6 item 1 and in the Constraints cwd-mutation bullet, state that every subtest folded into cli_integration_test.go drives reed through clihelp.ExecuteIn with the worktree as its argument, and calls neither t.Chdir nor a helper that changes the working directory. Either the reedcli rig gives a release helper that takes the worktree path and never calls os.Chdir, or the folded smokes that need deferHubRelease's chdir go into the serial recovery or teardown test in another file. Add an acceptance bullet: 'cli_integration_test.go and every rig helper it calls change no working directory (D4, D6).'"
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D6
    summary: "D6's 'TestSmokeCrashRecovery folds in here when it needs no LLM' leaves to Plan a fact the code already answers. The test imports no llmkit and starts no LLM, it is tier3 only by its tiergate.Require, it launches pwsh, and it registers its key before the first up, which D4's rule for recovery subtests forbids."
    fix: "In D6's Recovery list, replace 'TestSmokeCrashRecovery folds in here when it needs no LLM' with a settled decision. State that it needs no LLM (internal/reedcli/smoke_resume_test.go:88-190 holds no llmkit call), and that its claim, that a stale binding is cleared after a server kill and resume rebuilds the strand live, becomes the 'resume after the server is killed' subtest at tier2. In that subtest the hub key is registered after reed's first up, per D4, and the strand runs a portable launch line such as the package's smokeReapLaunchCmd in place of the pwsh line at :106. State that TestSmokeCrashRecovery is then deleted. Drop the matching auto-pick wording 'when it needs no LLM' in the support log's Turn 2 item 5 and in its question ledger. Unverified: that smokeReapLaunchCmd keeps a pane alive across resume; its body was not read."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D4
    summary: "D4 lets a subtest take a shared server when it names its own sessions, kills no server and asserts nothing about the whole session or client set. That lets in D5's bindings, mouse, tmux.conf-boot and server-config-pin subtests, which write server-wide options and key bindings that sibling subtests read, and the record pins no tmux fact on option or binding scope."
    fix: "Add a D4 server-sharing bullet: 'A subtest that sets or asserts a global (-g) or server (-s) option, binds or unbinds a key, sets a hook, or sources a config file takes its own key.' Pin the scope fact beside it: key bindings live in server-wide key tables, and -g and -s options apply to every session of the server, per the tmux(1) manual's KEY BINDINGS and OPTIONS sections at the repository's tmux floor. Unverified: which reed boot steps set options with -g or -s rather than per session; the bindings.go and serverconfig setters were not read."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md#D7
    summary: "D7 defines critical as a fault that 'lands wrong code, loses data, or kills or corrupts another worktree's session or processes'. The test-economy rule says 'lands wrong code, loses data, or corrupts a record or run state', so D7 drops the run-state clause. Its critical list also leaves out the session-name rewrite refusal, which meets D7's own definition."
    fix: "In D7, replace the definition line with the test-economy rule's own: 'Critical means the fault lands wrong code, loses data, or corrupts a record or run state.' Then add 'or kills or corrupts another worktree's session or processes' as this cut's reading of run state. Add to the critical list: the scrubbed-reed.json wedge (see F2); and a worktree name tmux would rewrite, which must leave no stray session on the shared server and keep the sibling's session. For that second fault, either keep a subtest that asserts the socket's session list after the refusal (from TestSmokeUpRefusesAWorktreeNameTmuxWouldRewrite, internal/reedcli/smoke_lifecycle_test.go:369-381), or state why the withOpLock-time refusal row RefusesARewrittenSessionName (internal/reedengine/server_test.go:493) and the kept TestSessionNameRewriteIsSilentAndExactTargetsMissIt together hold it."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#Acceptance criteria
    summary: "The criterion 'The test functions after the cut are only these' leaves out tests other sections keep: render's tier0 tests (Scope), the two source-scanning enforcement tests (D7), reedengine's existing tier0 plan, parse and classify tables (D1), TestRemoveDetach (see F3), and the tier0 tests of reedengine files no decision touches."
    fix: "Rewrite the bullet so that it bounds only what the cut changes: 'reedengine's and reedcli's tier1 and tier2 test functions after the cut are only the D5 and D6 flows, D5's and D6's serial process-global tests and D5's kept contract tests. Their tier0 test functions are D5's per-verb-family tests, D6's kept tier0 tests, the D2 and D3 tables, the existing tier0 tables D1 names, and the source-scanning tests D7 keeps. render's tests are unchanged.'"
  - id: F10
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D5
    summary: "D5's four families name no place for several tier2 files whose behaviours are not on any family's list: slacktoggle, overlay (the session reap), panememory, launchscript, spawn, namerepair, endsession, switch and strandops. So D5's 'folds into its family' step has no family to fold them into."
    fix: "In D5, add a placement rule for a tier2 test whose behaviour is on no family's list: it goes into the family whose verb it drives, so the strand verbs (spawn, launch script, name repair, end session, switch, strand ops, pane memory) go to family 1, and the session reap and Slack toggle go to family 2. Otherwise it is deleted under D7 when a D2 table row decides the same thing. Move no other text."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D5
    summary: "D5 says the sole-strand removal in contract_integration_test.go becomes a family-1 subtest, while also keeping each contract test that pins a doc.go wire behaviour as a test of its own. doc.go lists the last-pane fate that TestRemoveStrand_SoleStrandEmptiesSessionSucceeds pins. That test also never adds a strand after the removal, which is the half of TestSmokeRemoveLastStrandThenAddRunsTheNewCommand that D7 says it covers."
    fix: "In D5, say which applies to TestRemoveStrand_SoleStrandEmptiesSessionSucceeds: it stays a contract test under its name, or becomes a family-1 subtest. In either place, add a step that adds a strand after the removal and asserts it is live after a reconciling verb, so D7's cover for TestSmokeRemoveLastStrandThenAddRunsTheNewCommand holds. Evidence: internal/reedengine/contract_integration_test.go:570-683 adds its strand before the remove; internal/reedengine/doc.go 'Last-pane fate depends on the binary'."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D8
    summary: "D8's before figures are each package's moving latest value, with no measured time or host. reedcli's tier2 processes already reads 1035 against the table's 1036 (septim, 2026-12-19T15:29), so the before row cannot be re-read or matched the way the after figures are."
    fix: "In D8, add to the before table a measured column and a host column per row, read from lym gate report's package_costs latest entries the table uses. Correct reedcli's tier2 processes to the value whose measured time is stated. Change the sentence 'The before figures are each package's newest measured run (latest), read on 2026-12-19' so that it names those stamps. Drop 'on the same host' from the after-proof sentence, or state it as the after run's own host only, since the counts do not depend on the machine."
---

### [BLOCKING] The tmuxrec replay cannot show that the extracted verbs keep their tmux calls

**Location:** `_lym/discussion/decision-record.md` D2, and the acceptance criterion on unchanged call sequences.

**Issue:** D2 promises that an extraction keeps "the same reads in the same order, and no probe added", and the criterion names the `tmuxrec` replay as the check.
The four recordings drive only shuttle's session start, stop and paste and reed's status and pane listing (`internal/testkit/tmuxrec/scenarios_test.go:106-185`).
None holds a server rebirth, a window fix, a group prune, a window-target choice or a name reclaim.
Meanwhile D5 deletes the `_RealTmux` twins and keeps tier0 sequence tests only "such as paste-submit's".
An extraction that adds a probe before the generation read keeps every recording green.
All four lenses raised this.

### [BLOCKING] D7 deletes the only test of up's recovery from a lost reed.json

**Location:** `_lym/discussion/decision-record.md` D7, the lower-package bullet.

**Issue:** `TestSmokeSessionReconcile`'s subtest `UpSurvivesAScrubbedStateFileWhileTheSessionIsUp` (`internal/reedcli/smoke_lifecycle_test.go:127-181`) pins a past wedge, in which up and resume failed on every later call.
A grep of reedengine's integration tests finds no test that removes the state file under a live session.
D6's "stale state file" case is `TestSmokeStaleStateFile`, a different case.
The fault corrupts run state, so the test-economy rule counts it as critical, and the record's Goal ("No rule is left untested") fails with it gone.

### [MEDIUM] TestRemoveDetach pins reedcli's own rules, not reedengine's

**Location:** `_lym/discussion/decision-record.md` D7.

**Issue:** The rows `MarksRetiringBeforeSpawning`, `FailedSpawnClearsTheMark` and `FailedClearIsNamedInTheError` (`internal/reedcli/removedetach_test.go:81-98`) pin the order reedcli's remove verb runs over its own `spawnRemove` seam.
reedengine has no spawn, and a tier2 flow cannot make the spawn fail.
D6's "existing tables … stay" and D7's deletion disagree.

### [MEDIUM] The reedcli flows have no rule for process-global state

**Location:** `_lym/discussion/decision-record.md` D6.

**Issue:** The tier1 flow absorbs `t.Setenv` (`oomnotice_integration_test.go:88`, `placewindowchild_integration_test.go:323,350`) and a process-global pause gate (`endpairprocesses_integration_test.go:35`).
The recovery flow absorbs `t.Chdir` (`smoke_resume_test.go:95`).
D5's serial-test rule binds reedengine only.
`t.Setenv` and `t.Chdir` panic under a parallel parent, and the gate would leak into sibling subtests.

### [MEDIUM] Folding the smokes brings a chdir into the cwd-guarded file

**Location:** `_lym/discussion/decision-record.md` D6 item 1 and the Constraints cwd-mutation bullet.

**Issue:** `deferHubRelease` calls `os.Chdir` in its cleanup (`internal/reedcli/smoke_test.go:497,542`).
The smokes D6 folds into `cli_integration_test.go` call it, and that file holds no chdir today.
The allowlist reason in `cmd/lym/cwdmutation_test.go:32` would turn false, and the guard reads only the file itself.

### [MEDIUM] TestSmokeCrashRecovery's fate is left to a fact the code already answers

**Location:** `_lym/discussion/decision-record.md` D6, Recovery.

**Issue:** The test (`internal/reedcli/smoke_resume_test.go:88-190`) imports no `llmkit` and starts no LLM, so "when it needs no LLM" defers a settled fact.
It launches `pwsh` (line 106) and registers the hub key before the first `up` (line 94), which D4's recovery rule forbids.
What it asserts is the same as D6's own "resume after the server is killed" case.

### [MEDIUM] D4's sharing bound lets server-wide writes onto a shared server

**Location:** `_lym/discussion/decision-record.md` D4.

**Issue:** Bindings, mouse, tmux.conf boot and server-config pins (D5 families 3 and 4) name their own sessions and kill nothing, so D4 lets them share a server.
Their writes are server-wide and reach sibling subtests.
The record pins no tmux fact on the scope of options and bindings.

### [MEDIUM] D7's definition of critical departs from the test-economy rule

**Location:** `_lym/discussion/decision-record.md` D7.

**Issue:** D7 is grounded on "the test-economy rule's definition of critical", per the support log's question ledger.
The rule (`loom-fragment-test-economy.md`) reads "lands wrong code, loses data, or corrupts a record or run state", and D7 swaps the run-state clause for another-worktree damage.
Under the rule's wording, the scrubbed-state wedge is critical.
Under D7's own wording, the rewrite refusal that keeps a sibling's session is critical too.
The list names neither.

### [MEDIUM] The criterion on the remaining test functions excludes tests the record keeps

**Location:** `_lym/discussion/decision-record.md` Acceptance criteria.

**Issue:** Read literally, "The test functions after the cut are only these" deletes several kept tests: render's tests, which Scope keeps, the enforcement tests D7 keeps, the existing tier0 tables D1 relies on, and the tier0 tests of untouched reedengine files.

### [LOW] Several tier2 files fit no D5 family

**Location:** `_lym/discussion/decision-record.md` D5.

**Issue:** The files `slacktoggle`, `overlay`, `panememory`, `launchscript`, `spawn`, `namerepair`, `endsession`, `switch` and `strandops` each hold tier2 tests whose behaviours appear on no family list.
This is a gap in the placement method, not a missing enumeration: the fold step needs a family.

### [LOW] The sole-strand test is both kept and folded, and its cover is half

**Location:** `_lym/discussion/decision-record.md` D5.

**Issue:** D5 folds the sole-strand removal into family 1, yet it also keeps `doc.go`'s contract tests, which include the last-pane fate, as tests of their own.
The engine test never adds a strand after the removal, which is the half that D7 cites it to cover.

### [LOW] D8's before figures are unpinned

**Location:** `_lym/discussion/decision-record.md` D8.

**Issue:** `latest` moves with every run, and reedcli tier2 processes already reads 1035 against the table's 1036.
The rows give no measured time or host.

## Rejected

- Walkthrough F9, that a single-package tier1 or tier2 run of render prints no cost line: `lym gate report` shows render rows at tier1 (neve, 10:23) and tier2 (septim, 15:29) with measured stamps, so tier runs of render do record a cost.
- Bound-breaker's D2 aside, that some candidates already have test references: the lens itself left it unfiled, and D2 already says the argv functions are pure and get rows.
- Interactions F8 is merged into F2, the same scrubbed-state defect.

Focus verdicts: D6's tier1 verbs run over a hub with no tmux server today (each file uses `hubforge.CopyHub` or `lymbin` and names tier1), so its tier holds; its gap is process-global state (F4). D2's "Plan maps the full set" stands, since the writer was told not to do exhaustive research. Its gaps are the sequence check (F1) and the family placement (F10). Scope, Constraints and the criteria agree on the guard paths: D6 keeps `cli_integration_test.go`, `barpush_test.go` stays, and the reedengine `doc.go` cites only the three contract tests D5 keeps.
