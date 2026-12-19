---
verdict: BLOCKING
findings:
  - id: R2F1
    carries: F1
    origin: handler
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md#D2
    summary: "Two of D2's per-extraction sequence pins do not reach the decision they pin. The dead-holder reclaim is placed in strandNameLocked, but it lives in reclaimDeadNameLocked (internal/reedengine/strand.go:272, called at :672), and today's tier0 answers reach it only on a failed holder listing (strand_test.go:676). The generation pin names up's reads after a rebirth, but the only tier0 answers that reach the classification drive adoptPaneGenerationLocked directly. Open risks hands both questions to Plan with a halt, though the code answers them now. D2 also says the tmuxrec replays pin no extraction, but they do."
    fix: "In decision-record.md D2's candidate list, replace 'the dead-holder name reclaim inside `strandNameLocked` in `internal/reedengine/strand.go`' with 'the dead-holder name reclaim in `reclaimDeadNameLocked` in `internal/reedengine/strand.go`, which `AddStrand` calls'. Then, since its decision rows (absent pane, shell-only past the grace, live, hidden, paused, with children) run only at tier2 in `TestAddStrand_ReclaimsADeadHoldersName` (internal/reedengine/strand_integration_test.go:248), and its reads past the pane listing are engine liveness and pane age (strand.go:292-297), drop it from D2's candidates. Instead state, in D5's family 1 or in D2, that `TestAddStrand_ReclaimsADeadHoldersName` folds into family 1 as a subtest and holds the reclaim rule as a kept flow, and delete the pin bullet 'the dead-holder name reclaim: family 1's test, over add'. Replace the generation pin bullet with: 'the generation classification: the tier0 test of `adoptPaneGenerationLocked` taken from `internal/reedengine/generation_test.go`, whose `answerGenerations` scripts the classification's `list-sessions` and `display-message` reads; today these answers reach the absent and unidentifiable verdicts (`TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession`)'. Unverified: whether a row that has answerGenerations answer a live recorded session counts as a new scripted answer under the Constraints' stand-in rule. In the sentence 'It is built only from answers today's tier0 `fakeTmux` tests of the candidate's file already script', replace 'of the candidate's file already script' with 'already script, or the fake's default empty answer to an unscripted verb'. Add after the strand-window target's pin bullet that its calls, `list-panes -s` and then the strands-marker `list-windows`, are reached at tier0 through the fake's derived `@0` session listing and that default answer (internal/reedengine/faketmux_test.go, `fakeStrandWindow` and the `fakeTmux` doc). Drop the bullet 'pruneWindowGroups: family 1's test, ...', and say in its candidate line that it makes no tmux call (internal/reedengine/ownwindow.go:339-350), so it gets a table only. Replace the rationale sentence 'Those replays reach only the session start, stop, paste, status and pane-listing path, so they pin no extraction above; the tests named above do.' with 'Those replays reach the session start, stop, paste, status and pane-listing path. On it the recordings also hold the shell-window fix's `rename-window`, the strands-marker `list-windows` and the geometry and status-format pins, and a replay refuses any call its recording lacks (internal/testkit/tmuxrec/tmuxrec.go:399-421), so they pin those calls on that path; the tests named above pin the rest.' In the Acceptance criteria bullet on unchanged tmux call sequences, change 'for the session start, stop, paste and status path its scenarios reach' to 'for the session start, stop, paste, status and pane-listing path its scenarios reach'. Delete the Open risks entry, because the text above settles it. Unverified: that each folded or moved test still fails once the code it covers is broken."
  - id: R2F2
    carries: F8
    origin: lens:interactions
    severity: MEDIUM
    class: consistency
    location: _lym/discussion/decision-record.md#D7
    summary: "D7's critical list still leaves out faults that meet its own definition. TestSmokeOrphanSession's DownReportsTheSessionItAbandons guards against down reporting ok and deleting reed.json while the recorded session runs, a lost record. Its DiagnosticVerbsNameTheOrphanSessionRatherThanPointingAtResume guards against a refused resume leaving a second session on the shared server. TestSmokeTeardown's DownInOneWorktreeLeavesSiblingSessionAlive guards against a down killing another worktree's session. D6 gives the first two no destination, and covers the third only as 'down and teardown'."
    fix: "In decision-record.md D7, add three bullets to the list under 'These are critical:': 'down abandoning a live recorded session, reporting ok and deleting `reed.json` while the session runs (internal/reedcli/smoke_staterecovery_test.go, `DownReportsTheSessionItAbandons`)'; 'a refused resume of an orphan session leaving a second session on the shared server (same file, `DiagnosticVerbsNameTheOrphanSessionRatherThanPointingAtResume`)'; and 'a down in one worktree killing a sibling worktree's session, pane subtree or backing server (internal/reedcli/smoke_teardown_test.go, `DownInOneWorktreeLeavesSiblingSessionAlive`)'. In D6's Recovery list, extend the bullet 'an orphan session whose remove never kills a sibling's panes' so that it also names the orphan session's resume refusal leaving no second session, down naming the session it abandons without killing it, and the named remedy clearing the refusal, each a step of that subtest, and add that `TestSmokeOrphanSession` is then deleted. In D6's CLI lifecycle item, after 'down and teardown', add 'with down in one worktree leaving a sibling's session, pane subtree and backing server alive, on a hub of its own (D4)'. Unverified: that the folded steps still fail once the code they cover is broken."
  - id: R2F3
    carries: F4
    origin: lens:existing-paths
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md#D6
    summary: "D6's serial process-global list names the env vars and the pause gate but not the process-wide logger. The tier1 window flow takes in a placewindowchild test that captures it with logcapture.Capture (internal/reedcli/placewindowchild_integration_test.go:128), so a parallel flow would capture sibling subtests' log lines and reset the logger under them. D5's tier0 per-verb-family test likewise takes in TestEnsureShellWindow, which captures the logger (internal/reedengine/windoworder_test.go:169,214), and D5 does not keep it serial."
    fix: "In decision-record.md D6, in the sentence that lists the process-global state of the serial tests, after 'and the `pauserecord.InstallGate` of `TestEndPairProcesses` (`endpairprocesses_integration_test.go`)', add ', and the process-wide logger output and verbosity that `logcapture.Capture` and `logcapture.CaptureVerbose` repoint (`placewindowchild_integration_test.go`)'. In D5, after 'which names that state in a comment.', add 'The tier0 per-verb-family test runs serially too when it takes in a test that captures the process-wide logger, such as `TestEnsureShellWindow`.' Unverified by the handler: the existing-paths lens reports that the same placewindowchild test also resets `logger.SetDurableSinkDir` in a cleanup. Name that state in the list too if the plan writer's read confirms it."
  - id: R2F4
    carries: F7
    origin: handler
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md#D4
    summary: "D4 now states how tmux scopes key bindings and -g and -s options, and lists what reed's boot writes. It still states the tmux behaviour without the pin the rubric's unpinned-tool-fact rule asks for, and it gives no code site for the boot writes. So the next round has to repeat the check."
    fix: "In decision-record.md D4, after the sentence that ends 'is the value every session of the server takes unless it sets its own.', add: 'Pinned by tmux(1), as installed on this host: KEY BINDINGS says Keys are bound in a key table, and OPTIONS says the server has a set of global server options which do not apply to any particular window or session or pane, and that sessions which do not have a particular option configured inherit the value from the global session options.' After the sentence on what reed's boot writes, add the sites: '`bind-key -n` in `internal/reedengine/bindings.go`; `set-option -g remain-on-exit` and `-g mouse` in `internal/reedengine/lifecycle.go`; `-g destroy-unattached` and `-s exit-unattached` in `internal/reedengine/tmuxconf.go`.'"
prior:
  - id: F1
    status: open
    answer: "D2 now names a pin per extraction, and the acceptance criterion is narrowed. But the reclaim and generation pins do not reach their decisions, and the tmuxrec sentence is false. Carried as R2F1."
  - id: F2
    status: resolved
    answer: "D6's Recovery takes UpSurvivesAScrubbedStateFileWhileTheSessionIsUp on its own worktree, D7 lists the scrubbed-reed.json wedge as critical, and each other subtest of TestSmokeSessionReconcile is named in the CLI lifecycle item."
  - id: F3
    status: resolved
    answer: "TestRemoveDetach stays under D6's tier0 bullet with fakeStrandOps, and D4 folds fakeStrandOps into the rig."
  - id: F4
    status: open
    answer: "The rebuttal on t.Chdir is accepted: the crash-recovery subtest now drives clihelp.ExecuteIn. The logger capture is process-global state the list still leaves out. Carried as R2F3."
  - id: F5
    status: resolved
    answer: "D6 and the Constraints require ExecuteIn with no chdir in cli_integration_test.go, the release helper takes the path and never calls os.Chdir, and an acceptance bullet pins it."
  - id: F6
    status: resolved
    answer: "D6 settles that TestSmokeCrashRecovery needs no LLM, moves its claim to a tier2 recovery subtest registered after the first up with smokeReapLaunchCmd, and deletes it."
  - id: F7
    status: open
    answer: "The rebuttal is accepted: one config per shared server, with its own key for any subtest that sets its own value. The pin of the tmux scope fact is still missing. Carried as R2F4."
  - id: F8
    status: open
    answer: "The definition and the two named faults are fixed. Three faults that meet the definition are still missing from the list. Carried as R2F2."
  - id: F9
    status: resolved
    answer: "The bullet bounds only tier1 and tier2 functions and lists the tier0 kinds that stay. The wider 'tables of pure functions' wording is accepted."
  - id: F10
    status: resolved
    answer: "The placement rule is in D5. The Slack toggle in family 4 is accepted, because its test pins a server-boot fact."
  - id: F11
    status: resolved
    answer: "D5 moves the sole-strand removal into family 1 with an add after the removal, and says it pins no last-pane fate. internal/reedengine/doc.go:272 lists the fate for a true last pane, which Selvage prevents."
  - id: F12
    status: resolved
    answer: "The before table carries a measured stamp and host per tier, and reedcli's tier2 processes reads 1035."
---

### [BLOCKING] D2's reclaim and generation pins miss their decisions, and Open risks defers a settled fact

**Location:** `_lym/discussion/decision-record.md#D2`

**Issue:** The round-1 fix gave each D2 extraction a sequence test built only from today's tier0 `fakeTmux` answers. For two candidates, those answers do not reach the decision.

- **Dead-holder reclaim.** It is not inside `strandNameLocked`. That function only numbers a role or refuses a held name (`internal/reedengine/strand.go:231-258`). The reclaim is `reclaimDeadNameLocked` (`strand.go:272-308`), called from `AddStrand` at `strand.go:672`. Its decision reads the pane listing, then engine liveness and pane age (`strand.go:292-297`).
  - At tier0, only `TestAddStrand_FailedHolderListingIsTheAddsErrorAndTheHolderStays` (`strand_test.go:676`) reaches it, and only on the failed listing.
  - Every decision row runs at tier2, in `TestAddStrand_ReclaimsADeadHoldersName` (`strand_integration_test.go:248`).
  - The tmuxrec scenarios never add a strand under a held name, so no replay reaches it either.
  - The acceptance criterion "each D2 extraction's sequence test that D2 names passes unchanged" cannot hold for this candidate under the Constraints' no-new-answers rule.
- **Generation classification.** `answerGenerations` (`generation_test.go:137-155`) does script the classification's `list-sessions` and `display-message` reads, and `TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession` (`generation_test.go:163`) reaches them through `adoptPaneGenerationLocked`. But D2 names "up's reads of the recorded session after a server rebirth", which no tier0 answer drives.
- **Open risks** leaves both facts to Plan and tells Plan to stop on them. The rubric's deferred-research rule makes that a finding, and the code answers both today.

Two further defects sit in the same paragraph:

- **Strand-window target.** D2's rule says "of the candidate's file", but `windowtarget_test.go` scripts no answer. The sequence is reachable only through the fake's derived `@0` listing and its default empty answer.
- **tmuxrec sentence.** The rationale says the replays "pin no extraction above". Every recording holds `rename-window` and the strands-marker `list-windows`, and `Replay.answer` refuses any call the recording lacks (`internal/testkit/tmuxrec/tmuxrec.go:399-421`). The acceptance bullet also drops the pane-listing path that D2 names and that `scenarios_test.go`'s `listedStrands` reads.

Every lens raised parts of this, and they are merged here: existing-paths 1, 3 and 4; bound-breaker F-a to F-d; walkthrough F1, F2, F4, F6 and F7; interactions F-A, F-E and F-F.

### [MEDIUM] D7's critical list omits three faults that meet its own definition

**Location:** `_lym/discussion/decision-record.md#D7`

**Issue:** D7 reads run state to include killing or corrupting another worktree's session, but three faults that meet that reading are not on its list:

- **Down abandoning a live session.** `DownReportsTheSessionItAbandons` guards against down reporting `{"ok":true}` and deleting `reed.json` while the recorded session keeps running, which loses the record (`internal/reedcli/smoke_staterecovery_test.go`, subtest at :298).
- **Refused resume leaving a stray session.** `DiagnosticVerbsNameTheOrphanSessionRatherThanPointingAtResume` guards against a refused resume leaving a second session on the shared per-hub server (:248).
- **Down killing a sibling.** `DownInOneWorktreeLeavesSiblingSessionAlive` guards against a down in one worktree killing a sibling's session, pane subtree or backing server (`internal/reedcli/smoke_teardown_test.go`, subtest at :133).

D6's Recovery item names only the orphan session's remove case, so `TestSmokeOrphanSession`'s other subtests have no stated destination. The acceptance criteria, which keep only D6 flows, would then delete them.

The same defect as round 1's F8: the list leaves out faults that meet its definition. Merged from interactions F-C and F-H and walkthrough F3 and F9.

### [MEDIUM] D6's serial process-global list leaves out the process-wide logger

**Location:** `_lym/discussion/decision-record.md#D6`

**Issue:** `logcapture.Capture` repoints the process-wide logger and restores it in cleanup (`internal/testkit/logcapture/logcapture.go:42-53`). The placewindowchild test that calls it (`internal/reedcli/placewindowchild_integration_test.go:128`) goes into the parallel tier1 window flow, but D6's list names only the env vars and the pause gate.

The same holds for D5's tier0 per-verb-family test, which takes in `TestEnsureShellWindow`. That test's comment says it captures the process-global logger and so does not run in parallel (`internal/reedengine/windoworder_test.go:169`).

Merged from existing-paths 2, walkthrough F5 and interactions F-D and F-G.

### [LOW] D4's tmux scope fact has no pin

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** D4 states that key bindings live in server-wide key tables and that `-s` and `-g` options are server-wide. It gives no pin for this, neither the manual nor a test. The manual page installed on this host has it under KEY BINDINGS and OPTIONS. The boot writes D4 lists are at the sites the fix names: `bindings.go:179-189`, `lifecycle.go:512` and `:518`, and `tmuxconf.go:89-90`.

## Rejected

- **interactions F-B** (attach replaces the test binary through `syscall.Exec`, so in-process attach subtests cannot run): the premise is false. Under a test binary, `handOver` runs tmux as a child (`internal/reedcli/attach_unix.go:23-26`, `testing.Testing()`). The part that still holds is below the incremental bar; see below.
- **bound-breaker F-e and walkthrough F8** (the backslash rewrite class is dropped by a one-name refusal subtest): `internal/reedengine/server_test.go:207-212` holds the backslash, tab, newline and escape rows at tier0. The CLI subtest keeps the stray-session check, so each class is still detected.

## Below the incremental bar

This round is incremental, so it raises a new finding only at BLOCKING. These hold, but are not BLOCKING, and are recorded for the writer's next pass:

- **The ExecuteIn rule versus a built lym binary.** D6 says every subtest in `cli_integration_test.go` drives reed through `clihelp.ExecuteIn`. The folded `ColdAttachBootsThenFailsOnTheTerminalHandoverNotOnNoSession` runs a built lym binary through `lymbin.Run` with its directory set (`smoke_coldstart_test.go:36-43,81-92`). `AttachRendersInsideHarnessPane` types a built binary into a harness pane and checks, on Unix, that the attach replaced lym with tmux (`smoke_warmpath_test.go:160-180`). Neither changes the cwd, and the rule as worded would exclude both.
- **The retiring-key premise.** D7 deletes `TestStatus_ReportsRetiringPerStrand` because the CLI lifecycle flow "asserts" the retiring key. No reedcli tier2 test asserts it today, and a real detached remove shows `retiring: true` only between the mark and the child's removal. The case is not critical.

## The parent's added entry

The entry "Deletion goes by the redundancy report, one card per package" was recorded while this review was being written, and appears twice in the record. It sets how deletions are carded and proven. It does not touch D2's sequence pins (R2F1), and it relies on kept flows holding each rule. That is why D7's critical faults need the stated destinations R2F2 asks for, and why R2F2 stands.

## Focus verdicts

1. **D2, D5 and the sequence criterion:**
   - The shell-window fix (`TestEnsureShellWindow`), `shellOptionArgvs` (`TestPinGeometryOptionsLocked`) and `statusFormatPinArgvs` (`bar_test.go`, `bindingsplan_oplock_test.go`) are reached.
   - The strand-window target is reached only through the fake's defaults.
   - `pruneWindowGroups` makes no tmux call.
   - The generation pin names a path the answers do not drive, and the reclaim pin does not reach the decision (R2F1).
   - The tmuxrec scenarios reach more than D2 says.
2. **D7's kept cover:**
   - The removed-`reed.json` recovery and the rewrite refusal are kept, with destinations in D6 Recovery and the CLI lifecycle flow, and tier0 rows hold every rewrite class.
   - `TestRemoveDetach` is kept, and `TestRemove_ForegroundRemoval` stays as an existing tier0 table.
   - `TestSmokeOrphanSession` and the teardown sibling subtest lose critical cover (R2F2).
3. **Running the merged flows:**
   - D4's sharing rules run, and `KillOnCleanup` can register a key after reed's first boot through `start-server` (`tmuxkit.go:151-167`).
   - The env-var and gate subtests go to serial tests, but the logger capture does not (R2F3).
   - Nothing folded into `cli_integration_test.go` changes the cwd. `clihelp.ExecuteIn` seeds the cwd through `lymcwd.WithCwd` (`internal/clihelp/exec.go:238`), and the kept tier3 `t.Chdir` restores before `deferHubRelease`'s probe.
4. **Acceptance against Scope and D1, D5, D6, D7:** kept tests survive, apart from the destinations R2F2 names. The tmux bullet drops the pane-listing path (R2F1).
