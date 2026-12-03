---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/reedengine/serverpanes_test.go#TestServerPanes_SessionStrandsJudgesStrandsInTheirWindowAndIncarnation
    summary: "The tier-0 rows that replace the cut real-tmux tests answer the fake tmux with hand-written listings of what real tmux answers. PATTERN-test-stand-ins forbids that, and the fake's own file says such cases run at tier 2. The rules were also never moved into a pure part, as the board entry asks."
    fix: "Remove every hand-written tmux answer for a case real tmux can be driven into from the tier-0 rows this diff adds. The rows are in TestServerPanes_SessionStrandsJudgesStrandsInTheirWindowAndIncarnation (serverPaneLine), TestStrandWindowTarget_ResolutionOrder (windowtarget_test.go), the new rows of TestListReconcilePanesLocked_MovesShellWindowStrands (listreconcile_test.go), TestRepairNames_SessionCheck and TestWatchNames_RepairedAnswerChoosesTheNextWait (namerepair_test.go), TestAdoptPaneGenerationLocked (generation_test.go), the new rows of TestFollowSessionVia (follow_test.go), the new rows and sizeTests of TestAttachArgv_SelectsTheRelevantWindow and TestAttachArgv_MultiClientWarning (attach_test.go), and OpLockRepinsOnlyAStaleStamp (bindings_test.go). For each rule family, do one of two things. (a) Extract the decision into a pure function over reedengine's own parsed types: the window choice over the parsed follow or attach listing, the strands-window choice and incarnation check over []serverPane, the break-out choice over the parsed shell-window panes, and the stamp comparison over PaneGeneration. Table-test it at tier 0 with values of those types and keep one real-tmux step per family for the parse and the effect. No such pure function exists today (unverified for each family), so each is new production code with the method calling it. (b) Answer the fake from recordings under internal/testkit/tmuxrec, with their source noted beside them as PATTERN-test-stand-ins requires; that tmuxrec can record and replay these listing verbs is unverified. Rows that inject a failure or an answer real tmux never gives may stay on the fake, as faketmux_test.go's header allows. Where neither route fits a family, restore that family's removed tier-2 rows from the review base. Unverified: that each test still fails once the code it covers is broken."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/reedcli/smoke_warmpath_test.go:179
    summary: "Two assertions are loosened with no Loosened-Check trailer in the range: the warm-attach check now reads only unreadable, and the cold-add check no longer reads its error wording. The cold-add comment points at the wrong covering test, and the description leaves out the warm-attach narrowing and the dropped backward switch step."
    fix: "In internal/reedcli/smoke_warmpath_test.go (the WarmAttachWithAnUnreadableStateFile step), restore the check of all three substrings unreadable, reed.json and lym reed down on envelopeError. In internal/reedcli/smoke_coldstart_test.go (ColdAddOnAnUnreadableStateFileBootsThenFailsWithTheResidueAccepted), restore the removed loop asserting the same three substrings. Then drop the new comment line that says the wording is pinned by the state-recovery scenario: smoke_staterecovery_test.go pins only the status text could not be read, and the loader's wording is pinned by internal/reedengine/state_test.go TestLoadState_UnreadableFileIsActionable. If either cut is kept instead, the commit that makes it needs a Loosened-Check trailer naming it and a measured cause. Under the heading Behaviours the deleted tests pinned that nothing still reaches in _lym/landing/summary.md, add the warm-attach narrowing, if kept, and the dropped backward step from third to second in TestSwitchClient_StepsAClientFromItsOwnSessionInIDOrderAndWraps. Unverified: that the restored checks fail once the loader wording is broken."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/beamcli/autonomytoggle.go#stepAutonomy
    summary: "No test drives the toggle's write. If the lym config beam --set child ran in the wrong worktree, set the wrong key or value, or wrote somewhere the level read does not look, no test would fail. A wrong write puts an orch at full autonomy."
    fix: "Add one broad tier-1 test in internal/beamcli. Over a hubforge hub with a beam, run the autonomy-step verb's RunE with the working directory set to the beam's anchor, or call stepAutonomy from that directory; the test touches cwd, so it is not parallel and says so. Assert from literals that hubgeom.Autonomy of the beam reads on after one step from off and full after a second, and that the prime's level is unchanged. Unverified: how the test supplies selfexec.LymBinary under go test, since ResolveLymBinary refuses the test binary. It may need lymbin's prebuilt lym through an injectable executable seam on the step, which does not exist yet."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-tests
    location: internal/reedengine/panebin_test.go#TestComposeSwitchCommand
    summary: "Neither new compose function has a literal row: not composeAutonomyClickCommand's click line, which decides the worktree the click writes, and not composeAutonomyStateCommand's state line. The one test reaching them computes its expected values by calling them, which is tautological."
    fix: "Add posix and pwsh rows with literal expected lines for composeAutonomyClickCommand and composeAutonomyStateCommand to TestComposeSwitchCommand's table in internal/reedengine/panebin_test.go, beside the sibling Slack and RC rows. Add one unresolvable-executable row for each, expecting false and the Warn texts pinning no autonomy click and pinning no autonomy state line. The click row's expected line must cd into #{@lym_orch_dir}, not #{@lym_button_dir}. The table's row shape was read by the tests lens (panebin_test.go:453-585) and not by this reviewer."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:44
    summary: "The added decision fixes the before side on 8808bc6de, but the before runs were taken on 062712a75, and neither the description nor a commit gives the reason."
    fix: "For the run's parent, choose one of two: accept 062712a75 as the before side, the first commit after the button where the pin counts were corrected (17021a0ea and 062712a75 fix test pin counts), and have the description state that departure and its reason under Measurements; or take the three before runs per package at 8808bc6de, a figure the fixer cannot build, and replace the Before columns with them."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:41
    summary: "The added decision asks for one check run after the cut and at most one rerun per package and side. Measurements reports neither the check run nor whether a rerun was taken."
    fix: "Run lym gate test --host local --tier 2 --no-carry ./internal/reedengine -- -count=1 once on HEAD, and the same for ./internal/reedcli. Add both ok-line figures to Measurements in _lym/landing/summary.md as the check run, and state for each package and side whether a rerun was taken and its cause, or that none was."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/panebin.go#composeAutonomyClickCommand
    summary: "The click line chains cd into @lym_orch_dir with ; so when the cd fails on a stale or removed orch directory, autonomy-step still runs in run-shell's working directory. It then writes beam.autonomy of whatever worktree that is, without naming it."
    fix: "In composeAutonomyClickCommand, make a failed cd end the line before the verb runs, by wrapping sh.ChangeDirToWord(...) as sh.OrElse(<cd>, sh.ExitSuccess()) inside sh.DiscardOutput, so tmux still opens no view mode. Check that shell.Shell's OrElse exists for both dialects; only posixShell.OrElse was read. Also add the worktree name (location.WorktreeName) to stepAutonomy's success message in internal/beamcli/autonomytoggle.go."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/autonomytoggle.go#stepAutonomy
    summary: "The step writes the worktree file and reports that level as the new one. A local override of beam.autonomy wins over the worktree file in the lookup, so the effective level stays unchanged while the bar says is now X."
    fix: "In stepAutonomy, after the config child succeeds, read the level again with worktreeAutonomy(dir). When it is not the level just set, return an error naming the level the orch still reads and the way forward: unset the key in the worktree's local layer with lym config beam --layer local --unset autonomy, run in location.AnchorPath()."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/autonomytoggle.go#stepAutonomy
    summary: "Each click runs in the background (run-shell -b) as a read and then a write, with no lock across the read. Two quick clicks both read the same level and write the same next level, so an operator clicking twice to reach full lands on on."
    fix: "In stepAutonomy, hold a per-worktree file lock across worktreeAutonomy's read and the config child's write. Take the lock path from the lock package under the worktree's .lym, as PATTERN-lym-files requires. A second click then reads the level the first wrote."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: internal/beamcli/autonomytoggle.go#autonomyBarCmd
    summary: "autonomy-bar is a fresh process at each 5 s redraw, so hubgeom.Autonomy's once-per-episode warning resets each run. A level read that keeps failing warns at every redraw for every client, against logger's policy of warning once per episode in a poll."
    fix: "In autonomyBarCmd, read the level with hubgeom.AutonomyWithRefusal and print nothing when read is false, so a failed read draws no toggle and does not show as off. Unverified: whether AutonomyWithRefusal also warns through the same episode set. If it does, the bar needs a non-warning read in hubgeom, which does not exist yet, and the finding becomes a choice between accepting the repeated warnings and adding that read."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:909
    summary: "The overview lists every lym beam verb, the hidden dobby included, and describes reed's slack and away toggles. It names neither the new hidden autonomy-bar and autonomy-step verbs nor the autonomy toggle on line 3."
    fix: "In docs/overview.md, add the hidden lym beam autonomy-bar and autonomy-step to the beam verb list at line 909. Describe the autonomy toggle beside the slack and away toggles at line 1042: auto off, on or full, shown in a prime's or a beam's session, and a click stepping beam.autonomy through lym config beam."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/buttonrow.go:24
    summary: "The orchDirOption doc still describes the directory only as the one whose orch the Slack toggle switches, though the autonomy click and state line now read it too."
    fix: "Reword the orchDirOption doc in internal/reedengine/buttonrow.go to say it holds the orch directory the session's orch toggles read and act on, the Slack toggles and the autonomy toggle, and that a task's session holds the empty word and draws neither."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/testkit/tmuxrec/testdata/session-start-stop.json:230
    summary: "The stored real-tmux recordings still hold the old line-3 status format and option list, with neither the autonomy toggle nor the two autonomy options, so they no longer record what reed sets on a real server."
    fix: "Record the internal/testkit/tmuxrec/testdata/session-*.json recordings again from a real server with the recorder's write mode, the tier-2 run its recordings_realtmux_test.go names, and commit the regenerated files. The recorder's write flag was read by the affected-set lens and not by this reviewer."
  - id: F14
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:51
    summary: "The board entry asks for each package's package_budget_exempt row to be lowered or removed. The description concludes neither package needs an exemption, but does not name the rows to remove."
    fix: "Under Measurements in _lym/landing/summary.md, state the change for the hub's gate config: remove the package_budget_exempt rows of internal/reedengine and internal/reedcli. Give each package's highest run figure against the 60 s default as the reason."
  - id: F15
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:66
    summary: "The blast radius names reed, but the diff adds two lym beam verbs, and a wrong click writes beam.autonomy, which decides how far an orch settles runs without the operator. That reaches past reed."
    fix: "Change the Blast radius line in _lym/landing/summary.md to the one word beam."
  - id: F16
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/slacktoggle.go:26
    summary: "ShowToggleOutcome's two Debug messages still say Slack toggle, though the autonomy step calls it too. The bindingLines and bindingLinesLocked docs still call the lines what the Slack toggles' state job reads."
    fix: "In internal/reedengine/slacktoggle.go, change the two Debug texts to could not show a toggle's message and could not redraw the status bar after a toggle. In internal/reedengine/bindings.go, reword the bindingLines type doc and the bindingLinesLocked doc to name the Slack and autonomy toggles' lines."
---

### [BLOCKING] New tier-0 rows answer the fake tmux with hand-written listings, against PATTERN-test-stand-ins
**Location:** `internal/reedengine/serverpanes_test.go#TestServerPanes_SessionStrandsJudgesStrandsInTheirWindowAndIncarnation`, and the sibling rows the fix names in `attach_test.go`, `listreconcile_test.go`, `namerepair_test.go`, `generation_test.go`, `follow_test.go`, `windowtarget_test.go` and `bindings_test.go`.
**Issue:** PATTERN-test-stand-ins says a stand-in for tmux answers only what was "recorded from the real thing, never written by hand", and "No change adds a stand-in this rule forbids".
The diff deletes real-tmux tests and adds tier-0 rows answered by `fakeTmux` with hand-written listings.
Examples are `serverPaneLine`, the window and pane listings, the `list-clients` lines such as `tty0 100 30`, the follow listings and the marker answers.
These are cases real tmux gives.
`faketmux_test.go` itself says the fake serves only failures, answers real tmux never gives and call checks, and that "a case that reads what tmux answers runs in tier2 against a real server".
The rows also leave the board entry's split undone, "a rule that needs its corners tested moves into a pure part tested by table rows at tier 0":
the rules stay inside the I/O-performing `Engine` methods.
The code-scope lens raised the missing pure part as a MEDIUM scope finding; it is the same defect and is folded in here.
No commit carries a `Pattern-Departure:` trailer.

### [MEDIUM] Loosened unreadable-state checks with no trailer, and an inaccurate coverage pointer
**Location:** `internal/reedcli/smoke_warmpath_test.go:179`, `internal/reedcli/smoke_coldstart_test.go:191`
**Issue:** The warm-attach step used to require `unreadable`, `reed.json` and `lym reed down`, and now requires only `unreadable`.
The cold-add step dropped its wording check entirely.
No commit in the range carries a `Loosened-Check:` trailer.
The new cold-add comment says the wording "is pinned by the state-recovery scenario".
That scenario pins only status's `could not be read` text (`smoke_staterecovery_test.go:175`), not the loader's diagnosis.
The description's list of behaviours no test still reaches omits two cuts: the warm-attach narrowing, and the backward non-wrap switch step `{false, "second"}`.

### [MEDIUM] The autonomy write itself is untested
**Location:** `internal/beamcli/autonomytoggle.go#stepAutonomy`
**Issue:** The only new beamcli test pins `nextAutonomy` and `autonomyToggleWord`.
Nothing runs the step's resolve, its config child in the anchor, or the read-back the bar does.
A wrong worktree or key would set an orch's autonomy level unnoticed, and full autonomy lets runs land without the operator.

### [MEDIUM] The autonomy click and state lines have no literal rows
**Location:** `internal/reedengine/panebin_test.go#TestComposeSwitchCommand`
**Issue:** Every sibling toggle line is pinned literally, but the two autonomy lines are not.
`TestPinBindingsLocked_PinsTheToggleLinesOnlyWhenEverythingResolves` builds its expected lines by calling the compose functions it checks, so a click line that changed into `#{@lym_button_dir}` would pass.

### [MEDIUM] Before-side commit departs from the added decision
**Location:** `_lym/landing/summary.md:44`
**Issue:** The decision names `8808bc6de` as the before side, while the description reports `062712a75`.
The move is plausible, since `17021a0ea` and `062712a75` correct test pin counts, but it is stated nowhere.
Re-measuring at the decision's commit needs a build of another commit, so the call is the parent's.

### [MEDIUM] Check run and rerun count missing from Measurements
**Location:** `_lym/landing/summary.md:41`
**Issue:** The added decision asks for "one check run after" and caps reruns at one per package and side.
The table reports three runs per side only.

### [LOW] A failed cd into the orch directory still runs the step
**Location:** `internal/reedengine/panebin.go#composeAutonomyClickCommand`
**Issue:** `posixShell.Chain` joins with `; ` (`internal/shell/posix.go:83`), so the verb runs in run-shell's directory when the `cd` fails, and `stepAutonomy` writes whichever worktree that directory resolves to.

### [LOW] A local override makes the reported level wrong
**Location:** `internal/beamcli/autonomytoggle.go#stepAutonomy`
**Issue:** The lookup takes the local file first when it holds the key (`internal/dobbyengine/tasksetting.go`).
A click then writes the worktree file and reports a level the orch does not read.

### [LOW] Two quick clicks lose a step
**Location:** `internal/beamcli/autonomytoggle.go#stepAutonomy`
**Issue:** The click runs as `run-shell -b`, and the read and the write are not locked as one, so concurrent clicks read the same level and both write the same next one.

### [LOW] The bar job warns at every redraw on a failed read
**Location:** `internal/beamcli/autonomytoggle.go#autonomyBarCmd`
**Issue:** `hubgeom.Autonomy` warns once per episode through a package-level `EpisodeSet`.
Each `#()` job is a new process, so the episode is new at every redraw.

### [LOW] docs/overview.md misses the new verbs and toggle
**Location:** `docs/overview.md:909`
**Issue:** The beam verb list and the reed bar description stop at the old set.

### [LOW] orchDirOption doc names only the Slack toggle
**Location:** `internal/reedengine/buttonrow.go:24`
**Issue:** The autonomy click and state line now read the option too.

### [LOW] tmuxrec recordings predate the autonomy toggle
**Location:** `internal/testkit/tmuxrec/testdata/session-start-stop.json:230`
**Issue:** The recordings hold the old line-3 format and option list, so they no longer record what reed sets on a real server.

### [LOW] Budget-row outcome not stated as a change
**Location:** `_lym/landing/summary.md:51`
**Issue:** The board entry asks for the `package_budget_exempt` rows to be lowered or removed.
The description draws the conclusion but does not name the rows to remove.

### [LOW] Blast radius names less than the diff can break
**Location:** `_lym/landing/summary.md:66`
**Issue:** A wrong click write changes `beam.autonomy`, which governs the orch beyond reed's bar.
The two-way door holds: the landing itself pushes nothing, and a revert removes the button.

### [NIT] Slack wording left in shared toggle code
**Location:** `internal/reedengine/slacktoggle.go:26`
**Issue:** The Debug texts and two docs still describe only the Slack toggles.

## Rejected

- None of the lens findings was rejected. The code-scope lens's MEDIUM "pure part not built" finding is the same defect as F1 and is folded into it.
- I checked these candidates and judged them not defects.
  - `TestWatchdogReap` dropped its slept liveness check. `TestPlanReapCycle` (`internal/reedcli/watchdog_test.go:159`) pins the same rule at tier 0, so that check still holds.
  - The watchdog step now waits two listings after a non-last down instead of five cycles. With `IdleCycles` at 1000, only a stop can end the daemon early, and that would show within the first listing.
  - The zero poll fields on the `&Engine{}` in `overlay.go:278` are unreachable: that engine only calls `descendantClosurePIDs`.
