```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I looked for the test row that would fail if it broke.

**Per behaviour, the test that pins it:**

**reedengine, `ListServerPanes` and `SessionStrands`**
- One `list-panes -a` call serves every strand: `TestListServerPanes_ReadsEachStrandsLivenessFromOneListing`, which counts the calls (`fake.Count(serverListVerb) != 1`).
- Liveness and pane pid for a strand in the shell window, in another window, in its own window, with a dead pane, shell-only past the grace, with an engine in the foreground, in another session, and unbound: the same test's `want` table. It also pins `PanePID` as 0 for a dead pane and as the pid for a shell-only pane.
- An absent session reads every strand dormant, and a nil state reports nil: the same test (`SessionStrands("absent", …)` and the nil-state assertion).
- Order for finding the strands window:
  - The recorded shell pane wins over the marker: `TestListServerPanes_FindsTheStrandsWindow/TheRecordedShellPanesWindow`, where `@0` carries both the marker and the active flag.
  - The marker wins over the current window: `/TheMarkedWindowWhenTheShellPaneIsNotListed`.
  - The current window is the last fallback: `/TheCurrentWindowWithNoShellPaneOrMarker`.
  - No fallback to a window that is neither marked nor current: `/NotAnUnmarkedWindowThatIsNotCurrent`.
- Which errors read as an empty server: `TestListServerPanes_ReadsAnEmptyServerAsNoPane`, with the rows NoServerRunning, AnAbsentSocket and NoSession, plus AnotherFailure, which must error.
- `parseServerPanes` with a title holding spaces, an empty title, or an unparseable line skipped: **none** (F2).
- Shell-only pane younger than the launch grace reads live: no listing-specific row. It goes through the shared `engineAliveIDSet` predicate, which the existing Status tests pin. Not a finding.

**creelcli, `hubDelivery.Strands`**
- Two worktrees with strands share one listing, and liveness and pane pid map by GUID: `TestHubDelivery/"Strands lists the prime and the pair … from one server listing"` (`listings != 1` and the `want` struct).
- A strand the listing lacks reads dormant: `TestHubDelivery/"Strands reads a strand the server listing lacks as dormant…"`.
- A listing failure fails the call and names the worktree: the same subtest (`listErr`, `strings.Contains(err, pair)`).
- No server is listed when no worktree persists a strand: `TestHubDelivery/"Strands lists no server when no worktree persists a strand"`.
- A listing failure while the worktree's directory is gone is skipped as a teardown at INFO, and the next worktree lists the server again: **none** (F1).
- The session name creel looks up matches the session name reed's geometry gives the worktree: **none that is independent** (F3).
- The production `listServer` closure and `wireReed`: only the loomcli and battencli integration tests reach them. `notifystamp_integration_test.go` and `noticestamp_integration_test.go` persist strands and replay `session-not-started`, whose `list-panes -a` answers `no current target`. So only the empty-listing path is reached through the real wiring.

**tmuxrec**
- The listing agrees with the strand table at every step that did not fail: `checkListingAgrees`, called from `TestRecordings_Replay` and `TestRecordings_RealTmux`. It fails when `Listed` is missing while `Strands` is not, or when they differ.
- The recordings cover live strands (`started`, `pasted`, `resumed`) and a dead pane (`session-ends` `ended`, `pane_dead 1`). No recording has a shell-only pane past the grace; only the hand-scripted reedengine fake row covers it. LOW, noted inside F2's area and not raised separately.
- `Recording` keeps `Listed`: pinned indirectly, since the replay's `cmp.Diff(rec.Readings, got)` compares against recordings that carry `listed`.

**claudeengine**
- `CLAUDE_CONFIG_DIR` is cleared in `writeSessionTranscript`: a test-isolation change with no production behaviour, so nothing to pin.

**Findings:**

1. **F1 — MEDIUM, `consistency`, `internal/creelcli/delivery_test.go` (`TestHubDelivery_SkipsAWorktreeThatNoLongerResolves` table, ~L767–800).**
   No test covers a directory removed during the listing step. The two `ADirectoryRemoved…` rows and the `directoryGone` DEBUG-count branch were removed, and no commit in the range carries a `Loosened-Check:` trailer.
   The behaviour is still reachable. `worktreeStrands` sends a listing failure through `worktreeStepError`, which maps a missing directory to `errWorktreeGone`, and `wireReed` stats the `.git` entry. That runs at the first worktree with strands, and a later worktree retries the listing.
   Evidence: diff 001, L390–449; `internal/creelcli/delivery.go:354-359` and `:386-389`.
   The same gap covers the existing "reed state read fails with the directory gone" path: no `RemoveAll` remains in any creelcli test (grep in context).

2. **F2 — LOW, `design` (coverage gap), `internal/reedengine/serverpanes_test.go`.**
   No row gives `parseServerPanes` a title holding spaces, an empty title followed by commands, or an unparseable line to skip.
   The `SplitN(rest, " ", 8)` field count and the tail split are pinned only by single-word titles such as `t` and `shell`.
   Evidence: `serverpanes.go` diff 002, L52–85; test listing lines diff 002, L214–223.

3. **F3 — LOW, `design` (tautological key), `internal/creelcli/delivery_test.go` `newStubbedDelivery` (~L291–294).**
   The stub listing keys each worktree's liveness by `reedengine.SessionName(path)`, the same function production calls in `worktreeStrands`. No test checks that this name equals the one reed's geometry gives the worktree's session (`hubgeom.reedGeometry`'s `SessionName`).
   The real listing reaches creel only through `session-not-started`'s empty answer, so no row would fail if creel looked up the wrong session.
   Evidence: diff 001, L195 and L291–294; `internal/hubgeom/hubgeom.go:112`.

Tool calls:
- grep of the loomcli and battencli integration tests and all `_test.go` files for persisted reed strands and `SessionStrands` / `ListServerPanes` use. My context lacked whether any test reaches the production `listServer` closure with persisted strands.
