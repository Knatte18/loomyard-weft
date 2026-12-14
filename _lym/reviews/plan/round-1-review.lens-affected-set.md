```yaml
lens: affected-set
outcome: reported
```

**Lens: affected-set.** For each change, the set of readers I found and the cards that cover it.

- **Card 1** (`runproc` gains `RoleViewAction` and `Remove`): readers are `runproc/doc.go` (card 1), the anchor wait (card 6) and the hubview runner (card 7). The PATTERN-child-processes rule "No process removes its own record" stays true. **Covered.**
- **Card 2** (throttle reader moves to `gateslot`): readers are gatecli's `throttleOf`, `requestFarmLease`, `farmThrottles` and `setFarmThrottle`, plus `farmthrottle_test.go:111`. That line sits inside `TestHubThrottle_FollowsTheRecordOfTheHubsFarmMachine` (lines 73–133), which card 2 edits. **Covered.**
- **Card 3** (`setAutonomy` and `autonomySetLockName` move to `hubgeom`): readers are `autonomySetCmd` and `autonomytoggle_integration_test.go:49,67`, both covered. `beamcli/doc.go:16` still describes the verb correctly. `docs/research/bug-hunt-sessions.md:100` is a dated study, not a forced edit. **Covered.**
- **Card 4** (`GateHostOverrides`): a new export with no existing reader; its `PATTERN-config-layers.md` line is covered by card 4. **Covered.**
- **Card 5** (`OriginRecordsPushedAt`): new export; its readers are card 10 and `TestInstallRequiredSeams` (card 5). **Covered.**
- **Card 6** (`anchorDeps.ViewActions`, the new wait, help text): readers are `anchorFake` and its `deps()` in `anchor_test.go`, `hubAnchorDeps` in `anchordeps.go`, and the two tests. No doc names the pass wait. **Covered.**
- **Card 7, stop semantics** (`watchServer` now waits for a base-interval wake and a `check` before it returns `exitStopped`): readers are `docs/hub-view.md:29` ("exits … on SIGINT or SIGTERM", covered by card 7's docs edit), the `serve_linux_integration_test.go` cleanup (works with no action in flight), and `run_test.go#startRun`'s cleanup. **`startRun` is not covered.**
- **Card 7, other changes:**
  - `InboxItem.Ask`: `TestInboxItems` asserts field by field, so it is unaffected.
  - `State.Outcomes`: the `state.json` docs row (card 7) and `TestRun`'s first subtest (card 7). Covered.
- **Card 8** (frame gains a header slot): the `TestServer` `LayoutFrame` regex on `class="panel tile-0"` holds as long as the header is not that tile. **Covered.**
- **Card 9** (`panels` gains `farm`; the shipped template retiles):
  - Readers: `validateLayout`'s unknown-panel refusal text, asserted at `layout_test.go:50`; `ShippedTemplatePasses`; the panels table in `docs/hub-view.md`.
  - Only the docs are covered. **`TestValidateLayouts` `UnknownPanel` is not covered.**
- **Cards 7, 8, 9** (viewcli's call set grows to `gatecli`, `orchcli`, `gateslot`, `dobbyengine`, `reedengine`): the reader is the viewcli deviation entry at `pattern/PATTERN-cli-cobra.md:83`. **No card covers it.**
- **Card 10** (`HubRun`/`InboxItem` owner fields, pushed-records read): readers are `docs/hub-view.md:100` (card 10), `TestListHubs` and `TestInboxPanel` (card 10). **Covered.**
- **Card 11** (`startingState` DevDir; `writePage`/`loadLayouts`/`serveStatic` signatures; new State fields): `TestRun`'s first subtest is covered by card 11. No test calls the changed signatures. The `state.json` docs row is covered by card 11. **Covered.**

Findings:

1. **BLOCKING · consistency · `_lym/plan/09-hubview-farm-panel.md`.** Adding `farm` to `panels()` changes `validateLayout`'s refusal to "one of: farm, gate-runs, hubs, inbox". `TestValidateLayouts`' `UnknownPanel` row asserts the substring "one of: gate-runs, hubs, inbox", so that tier0 test fails. Card 9 does not list `internal/hubview#TestValidateLayouts`.
   - Evidence: `internal/hubview/layout_test.go:50`; `internal/hubview/layout.go:62-65`.
   - Fix: add `internal/hubview#TestValidateLayouts` under card 9's `**Edit:**` and change the row's expected text to include `farm`.

2. **BLOCKING · consistency · `_lym/plan/07-hubview-action-runner.md`.** Card 7 says that once `ctx` ends, `watchServer` calls `check` "at each wake of the base interval" before it returns `exitStopped`. `startRun`'s cleanup cancels `ctx` and then waits on `<-done` with no deadline, and its `After` is the fake clock, which fires only when a test calls `clock.wake`. Every `TestRun` subtest that leaves the server running into cleanup would therefore hang. Card 7 edits `runOptions` and `TestRun` but neither `startRun` nor a first `check` at `ctx` end.
   - Evidence: `internal/hubview/run_test.go:56-60,103-128`; `internal/hubview/run.go:281-285`.
   - Fix: have `watchServer` run `check(…, stopped)` at once when `ctx` ends and wake only while an action is in flight, or add `run_test.go#startRun` to card 7 so its cleanup advances the clock.

3. **LOW · consistency · `_lym/plan/09-hubview-farm-panel.md` (also cards 7 and 8).** `pattern/PATTERN-cli-cobra.md:83` lists the packages viewcli calls. Card 9 makes viewcli call `gatecli` (`FarmMachinesOfHub`), `gateslot` and `dobbyengine`; card 8 adds `orchcli` and `reedengine`. No card updates that entry, so the background goes stale.
   - Evidence: `pattern/PATTERN-cli-cobra.md:83`.
   - Fix: add `pattern/PATTERN-cli-cobra.md` under `**Extends:**` on card 9, naming every package viewcli newly calls.

Tool calls:
1. Grepped gatecli tests, the beamcli autonomy references, the `anchorDeps` literals and the hubview test call sites: the manifest lacked the full set of test readers.
2. Grepped the `TestRun` stop path, `TestInboxItems`' assertion style, role enumerations and template fixtures: needed to see which tests read the changed behaviours.
3. Read `run_test.go:40-128` (`fakeClock`, `runOptions`, `startRun`): the manifest held only that file's function list, not the stop harness.
4. Grepped `docs/hub-view.md` and the PATTERN files for hub-view statements: the manifest had not read that doc.
5. Read `PATTERN-cli-cobra.md:60-95`: the viewcli deviation entry was not in the manifest.
6. Grepped the fabriccli, gatecli and beamcli docs for anchor-wait and throttle-reader text: needed to check whether docs describe what cards 2, 3 and 6 change.

No throwaway repository was created.
