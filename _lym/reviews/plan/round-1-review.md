---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/11-reedengine-redundancy-cut.md#Intent
    summary: No card brings reedengine's tier0 functions to the set D5 and the acceptance criterion admit; card 1 folds six fakeTmux tests, and card 11 deletes only what the report marks removable and keeps every other tier0 test that drives a verb through fakeTmux.
    fix: "In card 11's Intent, add a step after step 3. Its search is `grep -l 'installFakeTmux\\|installIfAbsentTmux' internal/reedengine/*_test.go` over the tier0 files, with `^func Test` read in each hit. For every hit that is none of these, act whatever the report says: a card 1 family test, a D2 table, an existing table of a pure function, or an enforcement test. A test that pins a tmux call sequence folds into card 1's family test for its verb, as a subtest that keeps its assertions. A test whose rule a D2 table row holds is deleted (D5, D7). Name in the card the files the search finds today: attach_test.go, bindings_test.go, buttonclick_test.go, buttonrow_test.go, checkmark_test.go, endsession_test.go, follow_test.go, io_test.go, launchscript_cleanup_test.go, lifecycle_test.go, lifecycle_unix_test.go, listreconcile_test.go, lock_test.go, overlay_test.go, ownwindow_test.go, ownwindowplan_test.go, probe_test.go, reconcile_test.go, remotecontrol_test.go, selvagepane_test.go, serverpanes_test.go, spawn_test.go, strand_test.go, strandplan_test.go, switch_test.go, tmuxconf_test.go, tmuxfloor_test.go, window_test.go and windoworderplan_test.go. In step 2, make D7's deletion of tests of agentname's naming or shell's quoting rules unconditional, as card 19's step 3 makes it for reedcli. Unverified: that a folded subtest still fails once the code it covers is broken; run each folded subtest against a broken build before the commit."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/11-reedengine-redundancy-cut.md#Intent
    summary: "Step 6 of cards 11 and 19 reads a test newly listed under no coverage as a deletion that took a block's last holder, but a test's no-coverage reason comes only from its own run (cmd/testtiming/redundancy.go:33-35, 273-275), so the check cannot detect a lost last holder."
    fix: "In step 6 of card 11 and of card 19, replace the sentence that starts \"A test the second run lists under no coverage\" with this: a test newly listed under no coverage failed its own run, often over a deleted helper, and is fixed or restored. Then say that the proof that no deleted test was the only holder of a rule is that each report-driven deletion came from the first run's Removable set, the set the tool judges deletable together (redundancy.go:39-40)."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:affected-set
    location: _lym/plan/11-reedengine-redundancy-cut.md#Intent
    summary: Cards 11 and 19 grep only non-test files for citations of deleted tests, so header comments in kept test files that name files cards 1, 7 to 10 and 17 delete stay stale; the decision record's Scope keeps such docs true.
    fix: "In card 11's last paragraph, widen the grep to every kept _test.go file of internal/reedengine and correct each citing comment. The search finds today: bindings_test.go:4, lifecycleplan_test.go:3, namerepair_test.go:3, overlay_test.go:5, ownwindow_test.go:184, spawn_test.go:3, strand_test.go:10, tmuxconf_test.go:84, window_test.go:3, windoworder_test.go:4 and windoworderplan_test.go:4. In card 19, widen its grep the same way over internal/reedcli. In card 14, rewrite the internal/reedcli/smoke_test.go:78 comment that names smoke_proctree_test.go, along with the header."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/13-reedcli-tented-and-validator-tables.md#Intent
    summary: TestValidateVerbFlags asserts each switch, follow and button refusal against its literal message; D7 deletes tests that pin only error wording and keeps a refusal asserted by error kind, sentinel, envelope field or refused-or-allowed in a table.
    fix: "In card 13's Intent, change the TestValidateVerbFlags paragraph: every row, the four carried from TestValidateButtonFlags included, asserts refused or allowed (the error is nil or not), with no message literal. Drop the words \"each against its literal message\". Unverified: that the refused-or-allowed rows still fail once a validator is broken; they do for a validator that stops refusing, but not for one whose wording changes, which D7 leaves untested."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/08-reedengine-windows-layout-flow.md#Intent
    summary: "Cards 7 to 10 delete whole tier2 files, but their Intents list scenarios, not every test each file holds with its destination, and the method leaves a test unplaced: TestListSessions_RealTmux in overlay_integration_test.go:21 (four ordered steps on one server of its own, one of which stops the server) is named by no card or family map, which name only that file's session reap."
    fix: "In each Intent of cards 7, 8, 9 and 10, list per deleted file every top-level test it holds, read from the whole file, with the subtest or serial companion it becomes or the D2 table row that replaces it. In card 8, place TestListSessions_RealTmux as a subtest of TestWindowsAndLayout_RealTmux on a key of its own, since its AServerThatStoppedAnsweringIsNoServer step stops its server (D4). Add it to the overview's family map beside the session reap."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/06-reedengine-tier2-rig.md#Intent
    summary: "Card 6 says realtmux_pty_linux_test.go carries //go:build linux and then calls it untagged, and calls realtmux_pty_other_test.go untagged beside its //go:build !linux. It also moves scrubProbeEnv and attachedSession, which only one file uses (ensuresession_integration_test.go, remotecontrol_integration_test.go), against its own rule that a one-file helper stays with its test."
    fix: "In card 6's Intent, replace the two sentences \"... is untagged: it is a support file of the rig, with no test function.\" with one sentence: both pty files carry no tier, since they are support files with no test function, and only the build constraints above. Take scrubProbeEnv and attachedSession off card 6's Edit list and the move, and leave them to move with their tests in cards 7 and 9; or keep them and say why."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/16-reedcli-recovery-flow.md#Intent
    summary: "Card 16 lists the orphan subtest's steps \"in order\" as remove, refused resume, down, remedy, but TestSmokeOrphanSession runs the refused resume first, then remove, down and the remedy (smoke_staterecovery_test.go:248, 273, 298, 318)."
    fix: "In card 16's orphan bullet, list the steps in the test's order: the refused resume names the orphan and leaves no second session; remove never kills a sibling worktree's panes; down names the session it abandons without killing it; the named remedy clears the refusal."
  - id: F8
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/12-reedcli-window-decisions.md#Intent
    summary: "titlePrimeName decides nothing: fabricengine.PrimeName returns an empty name on every error (internal/fabricengine/worktreelist.go:114, 123), so it returns primeName in every reachable state, and its table rows check nothing."
    fix: "In card 12, drop titlePrimeName from Create and from the Intent and its table rows. terminalWindowTitle keeps its Warn line and passes PrimeName's answer on as today. windowTitleFallback stays as D3's title fallback."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/01-reedengine-verb-family-call-tests.md#Intent
    summary: The window-target subtest does not say whether AddStrand must succeed. The pinned pair fires in ensureSelvagePaneLocked's first listing (selvagepane.go:91), and the Selvage rebuild that follows hits an unscripted split-window, so the add likely returns an error.
    fix: "In card 1's window-target bullet, say that the subtest asserts only the adjacent call pair and the nil-state row, and ignores AddStrand's error, since the Selvage rebuild after the pair has no scripted answer, and adding one would break the Constraints' no-new-answers rule. Unverified: whether AddStrand errors there; the subtest must not depend on either outcome."
  - id: F10
    severity: LOW
    class: decision
    origin: handler
    location: _lym/plan/00-overview.md#Shared Decisions
    summary: "The overview sets aside the acceptance criterion's \"one rig support file\" per package: reedengine's rig spans three files, since the pty harness and ptykit compile only on Linux (attachgeometry_integration_test.go:1-9, internal/testkit/ptykit/ptykit_linux.go). The decision record has no entry that allows it."
    fix: "The parent rules on the criterion. Choice one: accept the three-file rig, realtmux_helper_test.go with realtmux_pty_linux_test.go and realtmux_pty_other_test.go, recorded as an Added after Discussion entry. Choice two: keep one rig file and leave the pty harness in a Linux-only file that is not the rig, which keeps the criterion's words but splits the rig in fact. The plan needs no change under choice one."
---

### [BLOCKING] Tier0 functions outside the admitted set stay

**Location:** `_lym/plan/11-reedengine-redundancy-cut.md`, Intent steps 2 and 3, with card 1.

**Issue:** D5 says the tier0 `fakeTmux` tests that pin a tmux call sequence "fold into one tier0 test per verb family", and that those which re-check a pure rule a table holds are deleted.
The acceptance criteria limit reedengine's tier0 functions to the D5 family tests, the D2 tables, the existing tables of pure functions and the enforcement tests.
Card 1 folds six tests.
Card 11 deletes only tests in the first report run's Removable set whose rule a kept row holds, and says "A test the report lists that pins a rule no kept row or flow holds stays".
It does nothing to the tier0 tests the report does not list.
Some 56 tier0 tests across about 30 files install `fakeTmux` and drive a verb, among them `TestOpenWindow`, `TestFollowRun`, `TestSwitchClientVia_IssuesOnlyTheThreeCommands`, `TestRunButtonVia`, `TestPinBindingsLocked_PinsTheToggleLinesOnlyWhenEverythingResolves`, `TestReconcileLocked_LogsTheUntrackedPanesItReaps`, `TestOpenOwnWindowLocked` and `TestSetWaitMark`.
None of them is a family test or a table of a pure function, and no card folds or deletes them, so the criterion cannot hold after card 11.
The added-after-Discussion entry hands the mechanical deletions to the report, but the folds into the family tests are new flows, which it leaves to the planner's cards.
Card 11 also gates D7's unconditional deletion of `agentname` and `shell` rule tests on the Removable set, which card 19 does not do for reedcli.

### [MEDIUM] The second report run cannot show a lost last holder

**Location:** `_lym/plan/11-reedengine-redundancy-cut.md` and `_lym/plan/19-reedcli-redundancy-cut.md`, Intent step 6.

**Issue:** A verdict's no-coverage reason belongs to that test's own run: a failed run, or one that covered no block (`cmd/testtiming/redundancy.go:33-35`, `:273-275`).
Deleting other tests never changes a kept test's own coverage, so the step's sign of a lost last holder cannot appear.
The proof the cards claim rests on the first run's Removable set alone.

### [MEDIUM] Comments in kept test files cite deleted files

**Location:** `_lym/plan/11-reedengine-redundancy-cut.md`, last paragraph; card 19's matching paragraph; card 14.

**Issue:** The cards grep only the package's non-test files.
The header comments of eleven kept reedengine tier0 files name the tier2 files cards 1 and 7 to 10 delete, and `internal/reedcli/smoke_test.go:78` names `smoke_proctree_test.go`, which card 17 deletes.
The decision record's Scope keeps true the docs that name a reed test file.

### [MEDIUM] Validator rows pin error wording

**Location:** `_lym/plan/13-reedcli-tented-and-validator-tables.md`, Intent.

**Issue:** `TestValidateVerbFlags` checks each refusal of `validateSwitchFlags`, `validateFollowFlags` and `validateButtonFlags` against its literal message (`switch.go:21-30`, `follow.go:19-25`).
D7 deletes a test that pins only error wording, and it keeps a refusal asserted as refused or allowed in a table.

### [MEDIUM] Deleted tier2 files are not accounted for test by test

**Location:** `_lym/plan/08-reedengine-windows-layout-flow.md`, Intent; the same method in cards 7, 9 and 10.

**Issue:** The rubric asks a card that deletes a test file to list every test that file holds and where each one goes.
Cards 7 to 10 give scenario lists and the blanket "every test of the deleted files".
That method already lost `TestListSessions_RealTmux` (`overlay_integration_test.go:21`).
Its steps run in order on a server of its own, and `AServerThatStoppedAnsweringIsNoServer` stops that server.
Card 8 names only the session reap, and the overview's family map does too.
The test reads the session listing, not a reap, so neither claims it.

### [LOW] Card 6 contradicts itself on build constraints and its move rule

**Location:** `_lym/plan/06-reedengine-tier2-rig.md`, Intent.

**Issue:** The Intent says `realtmux_pty_linux_test.go` "carries `//go:build linux`" and then that it "is untagged".
It says the same of the `!linux` file.
`scrubProbeEnv` (used only in `ensuresession_integration_test.go`) and `attachedSession` (used only in `remotecontrol_integration_test.go`) are moved, although the card's own rule leaves a one-file helper with its test.

### [LOW] Orphan steps listed out of order

**Location:** `_lym/plan/16-reedcli-recovery-flow.md`, Intent.

**Issue:** The card lists the orphan steps "in order" with remove first, but `TestSmokeOrphanSession` runs the refused resume first (`smoke_staterecovery_test.go:248`), then remove (`:273`), down (`:298`) and the remedy (`:318`).
Each step reads the state the step before it left.

### [LOW] titlePrimeName decides nothing

**Location:** `_lym/plan/12-reedcli-window-decisions.md`, Intent.

**Issue:** `fabricengine.PrimeName` already returns an empty name on every error (`worktreelist.go:114`, `:123`), so the function is the identity in every reachable state, and its rows test a wrapper.

### [LOW] Window-target subtest is silent on the add's outcome

**Location:** `_lym/plan/01-reedengine-verb-family-call-tests.md`, Intent.

**Issue:** The pair the subtest pins is emitted by `ensureSelvagePaneLocked`'s first `listStrandPanes` (`selvagepane.go:91`).
The Selvage rebuild that follows meets an unscripted `split-window`, so `AddStrand` may return an error the card does not mention.

### [LOW] One rig file per package is set aside without a record

**Location:** `_lym/plan/00-overview.md`, `## Shared Decisions`, "One rig per package".

**Issue:** The acceptance criterion asks for one rig support file per package.
The overview splits reedengine's rig over three files, since the pty harness compiles only on Linux (`ptykit` has the same split).
The reason holds, but no entry of the decision record allows the departure.

## Rejected

- repo-invariants F1 (card 6 misses `setFollow`, `currentWindow` and `expand` from the Linux-only files): these are methods of the file-local fixtures `bindingsFixture` (`bindings_integration_test.go:136,151`) and `barFixture` (`bar_integration_test.go:83`). The other files' uses are their own closures of the same names (`follow_integration_test.go:35,43`), so nothing crosses files.

## Focus departures

- "Server sharing and process-global state (D4 and D6) in cards 7 to 10 and 15 to 18 …": I read the server sources and the process-global setters of the reedcli tier1 files and the reedcli smoke tests (`KillOnCleanup`, `t.Setenv`, `logcapture`, `InstallGate`). I did not read every reedengine tier2 test body for server-wide options or whole-set assertions, so this round raises no finding on which reedengine subtests may share `PackageServer`. The cards defer that choice to D4's rules per subtest, and Code-Review should check it against the folded bodies.
- "Tier and platform mechanics …": I checked card 15's tier-purity question (the guard scans each file alone and skips support files, `cmd/lym/tierpurity_test.go:1-9`; no finding) and card 6's build constraints (F6). I did not check, test by test, that every platform-specific symbol a family file takes in is skipped by `runtime.GOOS`; the only Linux-only helpers I found are those card 6 moves to the pty file.
