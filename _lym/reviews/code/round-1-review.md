---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/reedengine/ownwindow_integration_test.go#TestSharedWindowResizeHook_RealTmux
    summary: "The new test skips by design on Windows with t.Skip, which PATTERN-test-speed's No test skips by design forbids; the file carries no build constraint, so Windows compiles and skips it."
    fix: "Move TestSharedWindowResizeHook_RealTmux, with its sharedPair and grow closures, out of internal/reedengine/ownwindow_integration_test.go into a new file internal/reedengine/sharedwindowresize_integration_test.go that opens with `//go:build !windows`, a blank line, a one-line file comment naming the window-resized hook test, and `package reedengine`. Delete the `if runtime.GOOS == \"windows\" { t.Skip(...) }` block and say in the doc comment that psmux lacks set-hook, so the file is not built on Windows. The helpers it calls (ownWindowDisplay, ownWindowNumber, ownWindowPaneOrigin, openRawWindow, newSharedServerEngine, windowSplitLayout, waitUntil) are package-level in files with no Windows-only constraint, so they stay visible. Drop the runtime import from ownwindow_integration_test.go if nothing else there uses it (TestOwnWindow_RealTmux still reads runtime.GOOS for @lym_unseen, so it likely stays)."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/reedengine/windoworderplan_test.go#TestOpenOwnWindowLocked
    summary: "The new tier0 table test skips the whole table on Windows with t.Skip(\"the unseen mark is never set on Windows\"), a skip by design PATTERN-test-speed forbids; only the @lym_unseen option is OS-bound."
    fix: "In internal/reedengine/windoworderplan_test.go TestOpenOwnWindowLocked, delete the `if runtime.GOOS == \"windows\" { t.Skip(...) }` block. Inside the row loop, before comparing options, set `wantOptions := tt.wantOptions` and on Windows drop the unseen entry: `if runtime.GOOS == \"windows\" { wantOptions = slices.DeleteFunc(slices.Clone(wantOptions), func(option string) bool { return option == \"@lym_unseen=1\" }) }`. Compare `options` against `wantOptions`. This is the shape TestMarkOwnWindowLocked in ownwindow_test.go already uses; runtime and slices are already imported in this file. Unverified: that markOwnWindowLocked sets nothing else OS-dependently, read only from TestMarkOwnWindowLocked's Windows branch."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/reedengine/tmuxconf_integration_test.go#TestBoot_TmuxConf
    summary: "The rewrite removes several tier2 assertions with no tier0 row or remaining test that pins the same behaviour, and no Loosened-Check trailer; the board entry asks to keep every pinned behaviour covered."
    fix: "Restore each dropped assertion on the rig that now holds its neighbours. (1) internal/reedengine/tmuxconf_integration_test.go TestBoot_TmuxConf: bring back the parallel subtest ParseErrorBootsAppliesNothingAndWarns as it stood at the base (conf lines `set -g @before yes`, `this-is-not-a-command`, `set -g @after yes`; boot through bootOwnServer; assert both options unset and the warning carries the conf path). Turn FileEndingTheSessionFailsTheBootAndLeavesNoServer back into a two-row table that adds the row UntargetedDestroyUnattached with the line `set destroy-unattached on`. (2) internal/reedengine/bar_integration_test.go TestBar_ThreeLinesExpandAsAClientRendersThem: restore the block that selects alpha's pane, zooms it with `resize-pane -Z`, asserts line 1 still contains shellLit, and unzooms, before the select of the second window. (3) internal/reedengine/bindings_integration_test.go TestBindings_KeysAndClicksThroughARealClient: after the Alt+Right step, removeRecord, send \\x1b[1;3D, awaitRecording and assertArgsEndInTmuxPath with `reed switch --prev --socket <socketPath> --client <client> --tmux`. In the lit follow-button step, read currentWindow before the click and, once follow reads off, sleep settleDelay and assert the window is unchanged and that recordPath does not exist. (4) internal/reedengine/ownwindow_integration_test.go TestOwnWindow_RealTmux: after Resume, restore the base assertion that the current window is the highest-index window of an own-window strand. It builds the own-window set from e.Status() and windowOfPane, picks the highest Index from listSessionWindows, then sets follow off. (5) internal/reedcli/cli_integration_test.go TestCommand_ColdHub step AddNotUp_SelfHealsAndSucceeds: after the status checks, assert the session holds the Selvage pane the boot body splits: `paneLiveOnSession(listPaneLines(t, tmuxBinaryPath(t), reedengine.ServerName(h.Path), reedengine.SessionName(worktree)), selvagePaneID(t, worktree))`. listPaneLines, paneLiveOnSession and selvagePaneID are package reedcli helpers in smoke_test.go and smoke_selvage_keepalive_test.go. Unverified: that tmuxBinaryPath lives in a file compiled with cli_integration_test.go, and that each restored assertion still fails once the code it covers is broken."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/reedcli/smoke_lifecycle_test.go#TestSmokeSessionReconcile
    summary: "The board entry targets 15 s for reedcli tier2, and the change description reports 21.8 s and 21.1 s after, under load 32–42, with only an unpaired earlier 7.4 s run under lighter load; whether that meets the target is the parent's call."
    fix: "Defer to the run's parent, who chooses one: accept reedcli tier2 as it stands, on the 7.4 s light-load run and the 21 s loaded runs, and record that call; or keep the 15 s bar measured under the description's load, which needs further cuts in internal/reedcli's tier2 suite. The candidates are the remaining serial steps of TestSmokeSelvage, TestSmokeAttach and TestStrandNamingAndList. No fixer change applies until the parent rules."
  - id: F5
    severity: LOW
    class: design
    origin: handler
    location: internal/reedcli/smoke_teardown_test.go#TestSmokeTeardown
    summary: "Two test limits are loosened with no Loosened-Check trailer: the sibling-liveness stability window drops from 2s to 500ms, and the remove-and-down cycles drop from 3 to 2."
    fix: "In internal/reedcli/smoke_teardown_test.go, put the assertSiblingStaysLive call's window back to 2*time.Second. In RemoveAndDownReapEveryProcessBeforeReturning, put the loop bound back to `cycle < 3` and the doc comment's \"two cycles\" and \"The second cycle\" back to three cycles and \"Several cycles\". Alternatively keep the new limits and add a commit whose message carries a Loosened-Check trailer naming both limits and a measured cause; a measured cause is required, and speed alone needs its figure."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedcli/watchdog_integration_test.go#TestWatchdogDaemon
    summary: "The window in which the boot signal must wake discovery shrank from 3.1 s to 2.25 s, and the pair engine's whole resolve, config load and Up now run inside it, so a slow boot on a loaded machine fails the test though the signal works."
    fix: "In internal/reedcli/watchdog_integration_test.go, split watchdogIntegrationEngine into a builder that resolves the worktree, loads config and calls reedengine.New, and a step that runs Up and registers the Down cleanup. In BootSignalWakesBackedOffDiscovery, build the pair engine before waiting for watchdogBackedOffCalls listings, and call only Up after unsignalledCycleAt is computed. The window then holds the boot's tmux work alone."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:70
    summary: "The change description says an assertion was dropped from tier2 only where a tier0 row pins the same decision, which F3's drops contradict, and it gives reedengine 192 tier0 tests before where the base holds 190."
    fix: "In _lym/landing/summary.md under Design decisions, once F3 is fixed, keep the sentence and drop the paragraph about the Resume viewer assertion, which F3 restores. If any F3 item is instead left dropped, name each dropped assertion there. In the Test counts line, change \"192 tier0 tests before\" to \"190 tier0 tests before\" (counted from each top-level Test function's tiergate.Require at 2e995d350)."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/reedengine/strandplan_test.go#TestLogColdAddAttribution_NamesTheSocketAndSessionOnlyWhenTheAddBooted
    summary: "The tier0 test pins the extracted helper alone; nothing now pins that AddStrandUnless calls it with the booted value EnsureSession returns, which the deleted tier2 test pinned through AddStrand."
    fix: "Replace TestLogColdAddAttribution_NamesTheSocketAndSessionOnlyWhenTheAddBooted with a table test in internal/reedengine/strandplan_test.go that drives e.AddStrand over installFakeTmux. One row scripts has-session to fail with exitCodeErr{code: 1} so EnsureSession boots, and one row has the session live. Each row asserts the attribution line with socket= and session= appears only for the cold row. Unverified: the full fake script EnsureSession and AddStrand need at tier0; if no fake script can carry AddStrand through a cold boot, keep the helper test and add a comment naming the wiring at strand.go:591 as untested."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/reedengine/ownwindow_test.go#TestRelayoutSharedWindowsLocked
    summary: "The expected set-hook argv is built by calling the production evenLayoutResizeHook, so the hook text is checked against itself."
    fix: "In internal/reedengine/ownwindow_test.go TestRelayoutSharedWindowsLocked, replace evenLayoutResizeHook(tt.wantLayout) in wantHook with a literal hook command per row, the string a window-resized hook must run, such as `select-layout even-horizontal` for the width rows and `select-layout even-vertical` for the height row. Read the exact text from evenLayoutResizeHook's body once and write it as a literal in a wantHook field of the row."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/reedengine/ownwindow_test.go#TestJoinGroupWindowLocked_SplitsTheFirstListedPaneInTheToldDirection
    summary: "The diff adds or moves narrow tests that broad tests beside them could hold: two join tests, a separate mark test, a corrupt-state Down test, a probe sequence test and a per-helper select test."
    fix: "Fold each into its broad neighbour. In ownwindow_test.go, merge TestJoinGroupWindowLocked_SplitsTheFirstListedPaneInTheToldDirection and TestJoinGroupWindowLocked_RefusesASilentlyReusedPane into one table test of joinGroupWindowLocked. Move TestMarkOwnWindowLocked's segment-color and group rows into TestOpenOwnWindowLocked in windoworderplan_test.go, then delete TestMarkOwnWindowLocked. In lifecycleplan_test.go, make TestDown_ListsEveryWindowsPanesOverACorruptState's corrupt state, call sequence and exact kill-session target assertions part of the SiblingLive row of TestDown_WritesTheDiscoverStopOnlyWhenItEndsTheServer. In probe_test.go, move the -V then list-commands sequence check onto TestProbeCapability's healthy row. In windoworderplan_test.go, drop TestSelectStrandWindowLocked if the replace path's tier0 coverage selects through it; otherwise keep it. Unverified: whether a tier0 test of the replace path exists."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedcli/smoke_test.go:203
    summary: "harnessShellBinaryPath's doc comment still says it serves the TestSmokeLifecycle harness session, which now runs in TestSmokeAttach."
    fix: "In internal/reedcli/smoke_test.go:203, replace \"TestSmokeLifecycle\" with \"TestSmokeAttach\" in the harnessShellBinaryPath doc comment."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: tools/sandbox/SANDBOX-REED-SUITE.md:325
    summary: "The suite doc names three TestSmokeLifecycle subtests that no longer exist."
    fix: "In tools/sandbox/SANDBOX-REED-SUITE.md lines 325, 363 and 364, rename the references. TestSmokeLifecycle/AttachRendersInsideHarnessPane becomes TestSmokeAttach/AttachRendersInsideHarnessPane. TestSmokeLifecycle/UpWithOnlyForeignPanesKeepsSessionUsable and TestSmokeLifecycle/ForeignPaneIsReapedNotAdoptedByAdd both become TestSmokeSessionReconcile/ForeignPaneIsReapedByUpAndNeverAdoptedByAdd."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/lifecycle_integration_test.go:3
    summary: "The file header still says the file proves what Down lists, but the listing check moved to lifecycleplan_test.go."
    fix: "In internal/reedengine/lifecycle_integration_test.go's file header, replace the clause about what Down lists with one saying the file proves against a real server that Down ends its session, ends the server only when no session remains, and writes the discover stop. Say that Down's listing and stop decisions are pinned in lifecycleplan_test.go."
---

### [BLOCKING] A new tier2 test skips by design on Windows

**Location:** `internal/reedengine/ownwindow_integration_test.go#TestSharedWindowResizeHook_RealTmux`
**Issue:** PATTERN-test-speed, "No test skips by design": a test that means something on one OS alone sits in a file only that OS compiles.
The base handled the psmux gap by not generating the resize subtests on Windows.
The rewrite calls `t.Skip("psmux lacks set-hook, ...")` in a file that carries no build constraint.
Windows therefore compiles the test and skips it, and the skip shows in every Windows gate log.

### [BLOCKING] A new tier0 table test skips by design on Windows

**Location:** `internal/reedengine/windoworderplan_test.go#TestOpenOwnWindowLocked`
**Issue:** The test opens with `t.Skip("the unseen mark is never set on Windows")`, so on Windows none of its placement, select or overview rows run.
Only the `@lym_unseen=1` option is OS-bound.
`TestMarkOwnWindowLocked` in the same package already shows the allowed shape: it drops that one expected option on Windows.
This breaks the same PATTERN-test-speed rule as F1.

### [MEDIUM] Dropped tier2 assertions with no counterpart and no Loosened-Check trailer

**Location:** `internal/reedengine/tmuxconf_integration_test.go#TestBoot_TmuxConf`
**Issue:** The board entry's How asks to keep every behaviour the old tests pinned covered.
The rubric makes each removed assertion with no remaining equivalent a finding when no `Loosened-Check:` trailer names it.
Each of these is something only a real tmux shows, and none has a tier0 row or a remaining test:
- a parse error in the operator file makes tmux apply nothing and the boot warn (`ParseErrorBootsAppliesNothingAndWarns`), deleted;
- an untargeted `set destroy-unattached on` ending the boot session fails the boot and leaves no server, a row dropped from `FileEndingTheSessionFailsTheBootAndLeavesNoServer`;
- zooming a strand pane leaves line 1's shell button lit, dropped from the bar test;
- Alt+Left dispatching `reed switch --prev` through a real client, and a click on the lit follow button keeping the window and running no jump, both dropped from the bindings test;
- the viewer ending on the newest relaunched own window after Resume, dropped from `TestOwnWindow_RealTmux`. The change description admits this drop but does not name it a parent correction (lens `code-scope`). `TestRelevantWindow` and `TestNewAgentWindowSelected` pin the rule but not Resume's relaunch order through follow;
- a cold `add` running the whole boot body, Selvage pane included. The deleted `ColdAddBootsAndAddsInOneCall` asserted it, and `AddNotUp_SelfHealsAndSucceeds` checks only the envelope, status and liveness (lens `code-tests`).

It is filed once, as the rubric asks for a recurring gap, and located at the site with the most of it.

### [MEDIUM] reedcli tier2 time against the 15 s target needs the parent's ruling

**Location:** `internal/reedcli/smoke_lifecycle_test.go#TestSmokeSessionReconcile`
**Issue:** The goal says "target 15 s each".
The change description's after-figures for reedcli tier2 are 21.8 s and 21.1 s, taken at a load of 32–42, against before-figures taken at 16–20.
It cites an earlier 7.4 s pass under lighter load with no load figure and no paired before-run.
Whether that meets the goal is a call the fixer cannot make.

### [LOW] Two test limits loosened without a trailer

**Location:** `internal/reedcli/smoke_teardown_test.go#TestSmokeTeardown`
**Issue:** `assertSiblingStaysLive`'s stability window drops from `2*time.Second` to `500*time.Millisecond`.
`RemoveAndDownReapEveryProcessBeforeReturning` runs 2 cycles where the base ran 3, a cycle count the old doc comment justified as giving async kill-server a chance to lag.
No commit of the range carries a `Loosened-Check:` trailer.

### [LOW] The boot-signal window now holds the pair's whole boot

**Location:** `internal/reedcli/watchdog_integration_test.go#TestWatchdogDaemon`
**Issue:** `unsignalledCycleAt` is computed after the fifth listing, as (2^4−1)×150 ms = 2.25 s; the base gave (2^5−1)×100 ms = 3.1 s.
`watchdogIntegrationEngine(t, pair)` then resolves, loads config, builds and boots inside that window.
The test can fail on a loaded machine though the signal works.

### [LOW] Change description claims the diff does not bear out

**Location:** `_lym/landing/summary.md:70`
**Issue:** "An assertion was dropped from tier2 only where an existing or new tier0 row pins the same decision" is contradicted by F3's list.
The before count of reedengine tier0 tests is 190, counted from each top-level `Test` function's `tiergate.Require` at the merge base, not 192.

### [LOW] Per-helper test of the extracted attribution line

**Location:** `internal/reedengine/strandplan_test.go#TestLogColdAddAttribution_NamesTheSocketAndSessionOnlyWhenTheAddBooted`
**Issue:** The deleted tier2 `TestAddStrand_LogsAttributionOnlyOnColdBoot` pinned that a cold `AddStrand` logs the line and a warm one does not.
The tier0 replacement calls `logColdAddAttribution(true/false)` directly.
So a change at `strand.go:591` that passed the wrong value, or dropped the call, passes every test.

### [LOW] Tautological hook expectation

**Location:** `internal/reedengine/ownwindow_test.go#TestRelayoutSharedWindowsLocked`
**Issue:** `wantHook` calls `evenLayoutResizeHook(tt.wantLayout)`, the function production uses to build the hook, so the hook text is never checked against an independent value.

### [LOW] Narrow tests a broad neighbour could hold

**Location:** `internal/reedengine/ownwindow_test.go#TestJoinGroupWindowLocked_SplitsTheFirstListedPaneInTheToldDirection`
**Issue:** These are narrow tests of single helpers sitting beside a table test that drives the same function or engine path:
- the new join test beside `TestJoinGroupWindowLocked_RefusesASilentlyReusedPane`;
- `TestMarkOwnWindowLocked` beside `TestOpenOwnWindowLocked`'s option assertions;
- the moved `TestDown_ListsEveryWindowsPanesOverACorruptState` beside the `SiblingLive` row;
- the moved probe-sequence test beside `TestProbeCapability`;
- `TestSelectStrandWindowLocked`.

### [LOW] Stale test name in a helper's doc comment

**Location:** `internal/reedcli/smoke_test.go:203`
**Issue:** `harnessShellBinaryPath` says it serves the `TestSmokeLifecycle` harness session; the harness step moved to `TestSmokeAttach`.

### [LOW] Suite doc names subtests that no longer exist

**Location:** `tools/sandbox/SANDBOX-REED-SUITE.md:325`
**Issue:** The doc names three `TestSmokeLifecycle` subtests at lines 325, 363 and 364, and the rewrite renamed or merged all three.

### [LOW] File header describes a check that moved

**Location:** `internal/reedengine/lifecycle_integration_test.go:3`
**Issue:** The header still says the file proves what Down lists, but `TestDown_ListsEveryWindowsPanesOverACorruptState` moved to `lifecycleplan_test.go`.

## Rejected

- The remeasure report's reedengine and reedcli figures are now stale against the changed tests. PATTERN-research-preamble requires a change acting on a study to update only the preamble and index entry and leave the rest of the report as it was. The constraint wins over the rubric's quoted-figure bullet.
- The code-tests lens noted that no test now checks that Resume of a shell-only strand keeps the Selvage pane. Selvage is no strand: `planResumeLaunches` (`lifecycle.go:194-218`) never launches it. `killReplacedOwnWindowPaneLocked` kills only a pane in an own window, which the `ReplacedPaneInAWindowWithoutTheOwnMarkerIsLeftAlone` row of `TestKillReplacedOwnWindowPaneLocked` pins. No path the assertion guarded is left unpinned.
- The dropped tier2 checks of the never-entered orphan reap, the empty-shell reap, the watchdog lock contention and trace file, the retired `below-parent` anchor and the ask default each have a remaining pin. Those are `TestPlanReapCycle`, `TestWatchdogReap` with an empty shell, `TestWatchdogCmd_ExitsZeroBeforeOrInsteadOfLooping`, `add_test.go`/`render/types_test.go`, and `buttonclick_test.go`'s `AnsweredCallWithAnEmptyAnswerTakesTheAskDefault`.
- The reduced debug-log smoke still pins the per-shape prune at `LYM_REED_DEBUG=2`. The child-only variable reaches the boot through `template_posix.yaml`'s `${env:LYM_REED_DEBUG:-0}`, so the seam keeps the old path.
