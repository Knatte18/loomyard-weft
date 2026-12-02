---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/serverpanes_integration_test.go#TestListServerPanes_ReadsAServerThatIsNotRunningAsNoPane
    summary: "The AServerKilledAfterItStarted row lists panes right after kill-server, the race commit 744cc87c7 fixed for ListSessions; a list-panes -a that reaches the dying server fails with 'server exited unexpectedly', which ListServerPanes returns as an error, so the row can fail under load."
    fix: "In the AServerKilledAfterItStarted socketKey func, after the kill-server call and before 'return key', wait until the key reads as no server, the way TestListSessions_RealTmux does: waitUntil(t, 10*time.Second, 'the killed server never read as no server', func() bool { _, err := ListSessions(base.cfg.Tmux, key); return err != nil && IsNoServer(err) }). ListSessions, IsNoServer and waitUntil are all in package reedengine, the package of this file; time is already imported there."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/reedengine/windoworder_test.go:207
    summary: "No test catches a regression of the fixed set path at windoworder.go:256: the tier0 row 'a failed rename logs one Warn and sets the episode option' matches any set-option naming shellCheckFailedOption and never checks its -t target, and the tier2 episode test only reaches the unset at line 261."
    fix: "In TestEnsureShellWindow's set-option loop (windoworder_test.go, around line 207), when the matched argv carries no -u, also require that the value after -t equals exactSessionWindowTarget(e.SessionName()), and report an error naming the argv otherwise. Unverified: that the row then fails with line 256 reverted to exactSessionTarget(session); run the tier0 test once with that revert to confirm."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/serverpanes_integration_test.go#TestListServerPanes_ReadsEachStrandsLivenessFromOneListing
    summary: "The shell-only, title-with-spaces and empty-title panes are listed without first waiting for their start shell to be the foreground command, so a pane read before the shell runs can read live and fail its not-live row."
    fix: "After the three openPaneWindow(t, e, '') calls and their select-pane -T titles, call waitForPaneCommand(t, e, pane, filepath.Base(e.cfg.Shell)) for shellOnlyPane, titledPane and untitledPane before ListServerPanes; waitForPaneCommand is defined in strand_integration_test.go in the same package. Add path/filepath to the file's imports."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/window_integration_test.go#TestOpenWindow_AgainstTheWindowsASessionHolds
    summary: "The row AWindowGoneBeforeItsReadBackIsStillOpened runs a stub that sleeps 0 seconds and asserts only a nil error, so whether OpenWindow's gone-window read-back branch runs depends on timing; the deleted tier0 row injected that failure every time."
    fix: "Drop the seconds '0' row from TestOpenWindow_AgainstTheWindowsASessionHolds, together with the 'tt.seconds != \"0\"' guard. Restore the deleted row in TestOpenWindow in window_test.go: name AWindowGoneBeforeItsReadBackIsStillOpened, script f.answer('new-window', '@7\\n', nil) and f.answerFormat(windowReadBackFormat, '', errors.New(\"can't find window @7\")), want WindowResult{WindowID: '@7', Name: name}, wantNewCalls 1. It is an injected failure, a case the fake still serves."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/reedengine/listreconcile_integration_test.go#TestListReconcilePanesLocked_MovesShellWindowStrandsOnRealTmux
    summary: "The moved test sorts both break-pane source lists, so the order of the moves is no longer asserted, while the base tier0 rows compared it exactly; no commit carries a Loosened-Check trailer for it."
    fix: "Pin the order instead of sorting: before recordTmuxCalls, read the shell window's pane order with mustTmuxOutput(t, e, 'list-panes', '-t', shellWindow, '-F', '#{pane_id}'), build wantBreaks by walking that order and keeping the ids whose index is in tt.wantMoved, and remove the two slices.Sort calls and their comment. Unverified: that production breaks panes in list-panes order; if it does not, keep the sort and add a commit carrying a Loosened-Check trailer that names this assertion and the cause."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/reedengine/overlay_integration_test.go#TestReapSessionPanes_RealTmux
    summary: "The subtest AnAbsentSessionIsAnError duplicates the 'list-panes failure still reaches kill-session' row of TestReapSession_CallOrdering_RealTmux, which already asserts that reapSessionPanes errors exactly when the session is absent."
    fix: "Delete the AnAbsentSessionIsAnError subtest from TestReapSessionPanes_RealTmux and keep EveryPaneOfEveryWindowIsListedWithTmuxsOwnFields."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/reedengine/window_integration_test.go#TestOpenWindow_WithNoSessionCreatesNothing
    summary: "A separate top-level test holds one case that was a row of the base TestOpenWindow table; the broad table TestOpenWindow_AgainstTheWindowsASessionHolds can hold it."
    fix: "Fold it into TestOpenWindow_AgainstTheWindowsASessionHolds as a row with a new field noSession bool: kill the session before recordTmuxCalls, expect errors.Is(err, ErrNoSession) and calls.Count('new-window') == 0, and return before the success assertions; then delete TestOpenWindow_WithNoSessionCreatesNothing."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/remotecontrol_integration_test.go:3
    summary: "File headers no longer describe what the diff moved in or out of their files."
    fix: "Update each header to its file's contents. remotecontrol_integration_test.go: add the RC mark read, markPaneRemoteControlOnVia and MarkRemoteControlOn. tmuxconf_integration_test.go: add serverIdentityLocked and guardBootSessionLocked. follow_integration_test.go and ownwindow_integration_test.go: limit 'one cold session serves every step' to the older tests, since the new ones take a fresh shared-server session. strand_test.go: drop the claim that the pane-targeting cases at the end of the file run through the execHook, since they moved to strand_integration_test.go. selvagepane_test.go: drop the create path, which moved to selvagepane_integration_test.go. spawn_test.go: name spawn_integration_test.go in place of the smoke tests for the reap order and status cases."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:24
    summary: "Two claims of the change description are not borne out: commits f42d30a9c and 1ea67aa1c name no covering test for the cases they delete, and the probe call-order test, which asserts only the calls reed sends, moved to tier2 although the description says such cases stay on the fake."
    fix: "Replace line 24 with a sentence the commits bear out, such as 'A case an existing tier2 test already pinned was deleted rather than moved.', or name each deleted case and its covering test there. In '## Design decisions', add that TestProbeCapabilityLocked_RunsVersionThenListCommandsThroughTmuxCmd runs in tier2 because a probe that bypasses TmuxCmd makes no call the recorder sees."
---

### [MEDIUM] Server-kill row lists before the killed server is gone

**Location:** `internal/reedengine/serverpanes_integration_test.go#TestListServerPanes_ReadsAServerThatIsNotRunningAsNoPane`

**Issue:** `kill-server` returns before the server exits.
Commit `744cc87c7` added a wait for this in `TestListSessions_RealTmux`, but this row calls `ListServerPanes` at once.
`ListServerPanes` reports "server exited unexpectedly" as an error, and the tier0 row `AnotherFailure` pins that, so the row fails whenever the listing reaches the dying server.

### [MEDIUM] The fixed set path of the episode option has no regression test

**Location:** `internal/reedengine/windoworder_test.go:207`

**Issue:** The defect this change found broke both the set and the unset of `shellCheckFailedOption`.
The tier2 episode test reads the unset back from a real server.
The set path is reached only by the tier0 failed-rename row, which accepts any `-t` value, so a revert of `windoworder.go:256` passes every test.

### [LOW] Shell-only panes are listed before their shell is in the foreground

**Location:** `internal/reedengine/serverpanes_integration_test.go#TestListServerPanes_ReadsEachStrandsLivenessFromOneListing`

**Issue:** The rows that expect a not-live strand assume the start shell is the foreground command.
`TestStatus_ReportsOwnWindowStrandsFromTheSessionListing` waits for that; this test does not.

### [LOW] The gone-window read-back row depends on timing

**Location:** `internal/reedengine/window_integration_test.go#TestOpenWindow_AgainstTheWindowsASessionHolds`

**Issue:** A real tmux cannot be made to lose the window reliably between `new-window` and its read-back.
The row passes whether or not the branch ran.
The case is an injected failure, which the fake still serves by the description's own rule.

### [LOW] The move order of shell-window strands is no longer pinned

**Location:** `internal/reedengine/listreconcile_integration_test.go#TestListReconcilePanesLocked_MovesShellWindowStrandsOnRealTmux`

**Issue:** The fixup `6abe712c4` sorts both sides of the `break-pane` comparison.
The base tier0 rows asserted the order, and no `Loosened-Check:` trailer names the change.

### [LOW] Redundant absent-session subtest

**Location:** `internal/reedengine/overlay_integration_test.go#TestReapSessionPanes_RealTmux`

**Issue:** `TestReapSession_CallOrdering_RealTmux` already asserts the absent-session error of `reapSessionPanes`, in the same file.

### [LOW] Narrow no-session test beside the broad OpenWindow table

**Location:** `internal/reedengine/window_integration_test.go#TestOpenWindow_WithNoSessionCreatesNothing`

**Issue:** The case was a row of the base table, and the moved table can hold it as a row.

### [LOW] Stale file headers

**Location:** `internal/reedengine/remotecontrol_integration_test.go:3`

**Issue:** Several headers still describe the file as it was before the move.
They omit tests that moved in, or still name tests that moved out.
I read the headers of `remotecontrol_integration_test.go`, `tmuxconf_integration_test.go`, `follow_integration_test.go`, `ownwindow_integration_test.go`, `strand_test.go` and `selvagepane_test.go`.

### [LOW] Change description claims the commits do not bear out

**Location:** `_lym/landing/summary.md:24`

**Issue:** The commit bodies of `f42d30a9c` and `1ea67aa1c` say only that already-pinned cases are dropped.
The probe call-order test is a calls-only case, and it runs in tier2 against the design decision the description states.

## Rejected

- Name repair's log lines are no longer asserted (lens code-tests). "reed: repaired pane title" is still asserted by `naming_integration_test.go:130` and `calleefailures_test.go:72`. The "reed: repaired session name" Info count is still asserted by the kept rows of tier0 `TestRepairNames_SessionName`. The exact `select-pane -T` argv gave way to a check of the resulting title and the call count, which pin the same outcome. Nothing is removed under the rubric's loosened-check rule.
- The `windoworder.go` change as unrequested scope, or as missing a `Root-Cause:` trailer (focus item). The moved episode test cannot pass without it, so the change is forced by a traced change. The answer key asks for no bug fix, so the rubric requires no trailer.
- Commits `b14e0d58e`, `af66c843c` and `744cc87c7` hiding a defect in the code under test (focus item). None does:
  - `b14e0d58e` fixes production.
  - `af66c843c` corrects how the test put a non-shell command in the foreground; Status compares against the start shell.
  - `744cc87c7` waits out tmux's own asynchronous exit in a test that kills its own server.
- Shared-server leaks between tests (focus item). Every `list-clients` and `has-session` the moved code paths run carries the session's exact target. Tests that kill a server, set a server-global option or assert the whole session set take their own server through `tmuxkit.Socket`, `newIntegrationEngine` or `newOwnServerEngine`.
- The time cap (focus item). The description gives 39.8 s before and 53.3 s after, with load averages and the 20–120 s variance caveat. The 13.5 s growth is under the 30 s cap.
