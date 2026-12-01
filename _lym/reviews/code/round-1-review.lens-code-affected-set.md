```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I listed what reads, calls or describes it and checked whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered**

1. **`worktreeOps.Status` and `shuttleOps.Status` removed** (`internal/creelcli/delivery.go`).
   - Set: no remaining production caller of `.Status()` in `internal/creelcli`; the delivery_test stubs.
   - Covered: the stubs were migrated to `strands`/`listErr`.
2. **New `wireReed`; `wireShuttle` refactored onto it.**
   - Set: `wireShuttle`'s callers, all through `newHubDelivery.wire`.
   - Covered: behaviour is unchanged, apart from the config and geometry load order, which has no observable effect.
3. **`hubDelivery.listServer` seam and the `serverListing` interface.**
   - Set: `newStubbedDelivery`; the production `listServer`; `NewHubDelivery` users in `loomcli/notifystamp_integration_test.go:69` and `battencli/noticestamp_integration_test.go:58`, which replay `session-not-started`.
   - Covered: that recording now holds `list-panes -a` answers (`no current target`).
4. **`Strands` and `worktreeStrands`: liveness comes from the listing, and the error step text changes to "list the tmux server through".**
   - Set: creelengine consumers of `Live`/`PanePID` (`chase.go:374`, `deliver.go:383`, `identity.go:159-166`, `verbs.go:330`), which read the fields unchanged; the `creelcli/doc.go` package doc, updated; the delivery_test error rows, updated.
   - Covered, apart from the liveness semantics (see the BLOCKING finding below).
5. **New `reedengine.ListServerPanes`, `ServerPanes.SessionStrands` and `StrandLiveness`.**
   - Set: the reedengine `doc.go` "liveness" section, updated; the `faketmux_test` `serverListVerb`, which already existed and is reused; `PATTERN-reed-panes`, `PATTERN-child-processes` and `PATTERN-test-only-code` (reachable from main through creelcli).
   - Covered.
6. **`tmuxrec.Reading.Listed` and `ListedStrand`, `Recorder.Recording` copying `Listed`, the four regenerated recordings.**
   - Set: `recordings_test.go` and `recordings_realtmux_test.go`, both updated; `landingshed/prreview_session_test.go`, which replays `session-not-started`; `PlayOutside`'s doc comment (`internal/testkit/tmuxrec/session.go:212-218`).
   - The doc comment is partly stale (NIT finding below).
7. **`claudeengine/sessionname_test.go`: `CLAUDE_CONFIG_DIR` is now cleared.**
   - Set: callers of `writeSessionTranscript`, which already use `t.Setenv` and so are not parallel.
   - Covered.
8. **Docs and rules.**
   - `docs/research/hub-services-cpu-profile.md:139,162` still says the listing "asks each worktree … for its tmux status". It is a dated measurement report under the prose rule's measurement exception, so it is not a finding.
   - `PATTERN.md` and `pattern/`: no declared changes, and none are needed. `PATTERN-test-stand-ins` is tested in the findings below.
9. **Commit messages.**
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers anywhere in the range.
   - Nothing names a departure that needs judging.

**Findings**

- **BLOCKING, design: `internal/reedengine/serverpanes.go:126` (`SessionStrands`).** The listing drops the pane-generation guard that every consumer of reed liveness relies on.
  - `Status` loads state through `loadOrInitStateLocked`, which runs `adoptPaneGenerationLocked` (`internal/reedengine/spawn.go:389`, `generation.go:121-157`). That clears every pane binding minted against another session incarnation, because "Tmux pane ids are server-global and restart at %0 on every server rebirth" (`state.go:78-86`).
  - `creelcli` loads raw state with `reedengine.LoadState` (`delivery.go`, `worktreeStrands`). `serverPaneFormat` carries no `session_id` or server pid either.
  - The clear happens in memory only ("every later load of the same file clears it again", `generation.go:146`), so stale bindings stay on disk after a server rebirth.
  - A recorded `%N` that now names another pane in the same-named session can therefore read `Live` with a wrong `PanePID`. Delivery would type into it, and `paneOfPeer` (`identity.go:159-166`) would misattribute a sender.
  - The summary's claim of "the same rules as `Status`" does not hold for this rule.
- **BLOCKING, design: `internal/creelcli/delivery_test.go:254-259` (`stubListing`) and `:280-296`.** The new stand-in breaks `PATTERN-test-stand-ins`.
  - `stubListing` is a hand-written stand-in for `reedengine.ServerPanes.SessionStrands`, another module's output, filling a seam that `reedengine` fills in production.
  - The rule says "No change adds a stand-in this rule forbids", and that "an interface the module under test declares does not make its fake the module's own" (`pattern/PATTERN-test-stand-ins.md`).
  - A real path exists: `NewHubDelivery` over `tmuxrec.PlayOutside`, as `loomcli/notifystamp_integration_test.go:69` shows.
- **NIT, consistency: `internal/testkit/tmuxrec/session.go:215`.** `PlayOutside`'s doc gives "A reed that reads the status of a session that is not running" as the example caller it serves. The creel delivery that replays it now makes a server listing, not a status read.

Tool calls:
1. Searched creelcli for remaining `.Status()` callers, for consumers of `tmuxrec.Reading`, and for docs that describe a per-worktree status. Context lacked callers outside the diff.
2. Read `PlayOutside` in `tmuxrec/session.go`. Context lacked how replay consumers answer the new `list-panes -a` call.
3. Searched for "status" wording in the tmuxrec, creelengine and creelcli docs, and for users of `session-not-started`. Context lacked the doc text of the affected kit.
