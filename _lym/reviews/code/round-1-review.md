---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/reedengine/serverpanes.go#SessionStrands
    summary: The server listing judges recorded pane ids without the pane-generation check Status runs, so after a tmux session or server rebirth a stale binding can read live against another pane and creel delivers into it.
    fix: "In internal/reedengine/serverpanes.go, add the session incarnation to serverPaneFormat: insert #{session_id}, #{pid} and #{session_created} as space-separated fields after the session name's tab (before #{window_id}), and widen parseServerPanes' SplitN count and field indexes to match. Store them on serverPane as a PaneGeneration (TmuxSessionID, ServerPID, Created; SessionName set to the session). In SessionStrands, after filtering the session's panes, when st.PaneGeneration.Recorded() and the listed panes' generation is not st.PaneGeneration.SameIncarnation of it, judge a copy of st whose strand PaneIDs and SelvagePaneID are cleared (never mutate the caller's st), so every strand reads Live false with PanePID 0, as Status does after adoptPaneGenerationLocked clears the bindings. Rewrite the SessionStrands doc comment to name this rule. Add a row to TestListServerPanes_ReadsEachStrandsLivenessFromOneListing (or a new table row) where st.PaneGeneration names another session id and a strand's recorded pane id is listed live in the session: want Live false, PanePID 0; and a row with a matching generation that still reads live. The format change alters the recorded argv, so regenerate the four internal/testkit/tmuxrec/testdata recordings with the recording command they name (TestRecordings_RealTmux, real-tmux tier). Update _lym/landing/summary.md where it says the listing uses the same rules as Status to name the generation check. Unverified: that the recording command can be run from this run's gate tiers; it needs real tmux."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/creelcli/delivery_test.go#stubListing
    summary: The diff adds stubListing, a hand-written stand-in for reedengine's ServerPanes output filling a seam reedengine fills in production, which PATTERN-test-stand-ins forbids a change to add.
    fix: "In internal/creelcli/delivery_test.go, delete stubListing and the strands and listErr fields of stubOps, and stop replacing delivery.listServer with a stub in newStubbedDelivery: keep the production listServer, built by newHubDelivery over a reedengine.Outside from tmuxrec.PlayOutside (as internal/loomcli/notifystamp_integration_test.go:69 builds NewHubDelivery). Keep the one-listing and no-listing assertions as a counting wrapper that calls the real listServer (the rule allows a wrapper that counts calls and passes each to the real module). Provoke the listing failure in the real module through the state it reads, for example by making the failing worktree's reed config or .git entry unreadable with permkit.Chmod, and assert the error names that worktree. The liveness rules themselves are pinned in internal/reedengine/serverpanes_test.go; for the GUID-to-Live and PanePID mapping in worktreeStrands, replay a recording whose step holds a live strand. Unverified: whether tmuxrec.PlayOutside over an existing recording (session-start-stop or session-ends) can answer one list-panes -a call at a live step out of the recorded order, and whether it can serve two worktrees' sessions in one hub; if it cannot, record a new tmuxrec scenario for it, or move the mapping assertion to a test that needs no second session."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-tests
    location: internal/creelcli/delivery_test.go#TestHubDelivery_SkipsAWorktreeThatNoLongerResolves
    summary: Two skip rows (a directory removed during a later step is a teardown at INFO) and their DEBUG-count branch were removed with no Loosened-Check trailer, while the behaviour is still reachable through the listing step, and the change description wrongly says no per-worktree step is left to interrupt.
    fix: "In internal/creelcli/delivery_test.go, add a subtest outside the table (the table's loop seeds the prime with a strand, so the listing would be taken through the prime): seed only the pair with a strand, wrap delivery.listServer so the wrapper removes the pair's directory with os.RemoveAll and then calls the real listServer, and assert over two Strands calls that the skip logs at INFO once and at DEBUG once, and that the call returns no error. In _lym/landing/summary.md, replace the Design decisions bullet saying there is no per-worktree step left to interrupt with one saying the listing step, taken at the first worktree that persists a strand, still skips that worktree when its directory is gone, and that a later worktree lists the server again. Unverified: that the real listServer fails once the directory is removed (wireReed's hubgeom.ReedGeometry stats the worktree's .git entry, which should fail) rather than answering from config read earlier."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/sessionname_test.go:14
    summary: The diff clears CLAUDE_CONFIG_DIR in writeSessionTranscript, a test-isolation fix in a package the task does not touch, which the board entry does not ask for and no traced change forces.
    fix: "Restore internal/shuttleengine/claudeengine/sessionname_test.go to its merge-base content by removing the added doc line and the t.Setenv(claudeConfigDirEnv, \"\") line from writeSessionTranscript, so the fix lands in its own task. Unverified: whether claudeengine's tests pass without it in a session that sets CLAUDE_CONFIG_DIR; if the gate needs it, keep it and add a sentence to _lym/landing/summary.md naming it as a test-isolation fix the gate required."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/reedengine/serverpanes_test.go#TestListServerPanes_ReadsEachStrandsLivenessFromOneListing
    summary: No row gives parseServerPanes a pane title holding spaces, an empty title followed by commands, or an unparseable line, so the eight-field split and tail split are pinned only by one-word titles.
    fix: "In internal/reedengine/serverpanes_test.go, add listing lines to TestListServerPanes_ReadsEachStrandsLivenessFromOneListing: an own-window strand whose title holds spaces and whose tail carries claude as the current command (for example \"worktree\\t@6 0 0 1 %10 0 4330 ly pair impl\\tclaude\\t/bin/bash\"), which must read Live true with PanePID 4330; a strand with an empty title and claude as the current command (\"worktree\\t@7 0 0 1 %11 0 4331 \\tclaude\\t/bin/bash\"), Live true with PanePID 4331; and an unparseable line (\"worktree\\tgarbage\"), which must be skipped without changing any other strand's result. Add the two strands to st and their expected StrandLiveness to want."
---

### [BLOCKING] The server listing skips the pane-generation check

**Location:** `internal/reedengine/serverpanes.go#SessionStrands`

**Issue:** `Engine.Status` loads state through `loadOrInitStateLocked` (`internal/reedengine/spawn.go:373`).
That runs `adoptPaneGenerationLocked` (`internal/reedengine/generation.go:121`), which clears every pane binding when the recorded session incarnation (session id, server pid, created time) differs from the live one.
Pane ids restart at `%0` on every server rebirth (`internal/reedengine/state.go:78`).
The clear happens in memory and is never saved, so `reed.json` keeps stale bindings on disk after a rebirth.
`worktreeStrands` reads state with plain `reedengine.LoadState`, and `serverPaneFormat` carries no session id, server pid or creation time.
`SessionStrands` therefore matches a stale recorded `%N` against whatever pane now holds that id in the same-named session.
When that pane runs an engine, such as another strand's, the stale strand reads `Live` with that pane's pid.
Delivery then types into the wrong agent (`internal/creelengine/deliver.go:383`), and `paneOfPeer` (`internal/creelengine/identity.go:159`) can stamp a sender as the wrong strand.
The old status path read such a strand as not live.
The change description's claim that `SessionStrands` uses "the same rules as `Status`" does not hold for this rule.

### [BLOCKING] stubListing adds a stand-in for reedengine's output

**Location:** `internal/creelcli/delivery_test.go#stubListing`

**Issue:** `PATTERN-test-stand-ins` says a test never hand-writes another module's output, and that "No change adds a stand-in this rule forbids".
A seam the module under test declares does not make its fake the module's own when another module fills it in production.
`listServer` is filled by `reedengine.Engine.ListServerPanes`.
`stubListing` hand-writes the liveness `ServerPanes.SessionStrands` reports, so it is a stand-in for reedengine.
The diff adds it in place of the older `Status` stub.
A real path exists: creel's integration tests build `NewHubDelivery` over `tmuxrec.PlayOutside`.

### [MEDIUM] Removed directory-gone rows leave a reachable skip path uncovered

**Location:** `internal/creelcli/delivery_test.go#TestHubDelivery_SkipsAWorktreeThatNoLongerResolves`

**Issue:** The rows `ADirectoryRemovedBetweenTheResolveAndTheStatusIsATeardownAtInfo` and `ADirectoryRemovedWhileWiringIsATeardownAtInfo` were removed, together with the `directoryGone` DEBUG-count branch.
No commit in the range carries a `Loosened-Check:` trailer, and no other creelcli test removes a worktree directory.
The behaviour they pinned is still in the code.
`worktreeStrands` passes a listing failure through `worktreeStepError` (`internal/creelcli/delivery.go:354`), which maps a gone directory to `errWorktreeGone`.
The listing runs through the first worktree that persists a strand, so removing that worktree mid-listing is a teardown skip.
After it, the next worktree lists the server again.
The change description's reason for dropping the rows, "there is no per-worktree step left to interrupt", is not borne out by the diff.

### [LOW] Unrequested test-isolation change in claudeengine

**Location:** `internal/shuttleengine/claudeengine/sessionname_test.go:14`

**Issue:** Commit `cee013008` clears `CLAUDE_CONFIG_DIR` in `writeSessionTranscript`.
The board entry asks only for creel's strand listing, and no traced change forces this edit.
The change description does not mention it.

### [LOW] parseServerPanes has no row for multi-word or empty titles

**Location:** `internal/reedengine/serverpanes_test.go#TestListServerPanes_ReadsEachStrandsLivenessFromOneListing`

**Issue:** Strand pane titles are full strand names, which can hold spaces.
The eight-way `SplitN` and the tab-split tail decide the current command that the shell-only rule reads.
Every listing line in the new tests has a one-word title, so a split that took a title word as the pane id or pid would pass.

## Rejected

- code-correctness F2 (a strand started between the listing and a later worktree's state read reads not live): the next delivery poll retries, and the old per-worktree status read had the same window, so this is no defect.
- code-tests F3 (the stub keys liveness by `reedengine.SessionName`, the function production calls): this belongs to the stand-in in F2 and goes away with its fix. `hubgeom.reedGeometry` sets the session name with the same function from the same worktree path, so production cannot disagree.
- code-affected-set NIT (`PlayOutside`'s doc names a status read of a session that is not running as its example): the doc presents it as one example, and status replays such as landingshed's still match it, so the doc is not wrong.
- The research doc `docs/research/hub-services-cpu-profile.md` still describes the per-worktree status read and quotes the 10 % figure. It is a dated measurement report, which the prose rules exempt, and the change description cites it only as the motivating measurement.

## Focus departures

- Focus entry 4 asks whether one listing covers every worktree. I judged the socket and session names, which are both per hub and match per worktree. I did not separately check a per-worktree `reed.tmux` override, which would make the binary differ. A hub's reed config layers come from the hub, so I judged that case not worth a finding.
