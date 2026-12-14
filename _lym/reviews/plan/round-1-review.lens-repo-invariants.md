```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. For each card I checked reflective seam tests, the tier tag of each new test, docs and patterns the card makes false, and whether the card passes its own gate after the cards before it.

**Per-card list**

| Card | Check | Status |
|---|---|---|
| 1 | Reflective seam test | Held. `runproc` has none. |
| 1 | Leaf import set | Held. `Remove` needs only `os`, already imported. |
| 1 | Docs | Held. `runproc/doc.go:23` "No process removes its own record" stays true; the card extends `doc.go`. |
| 1 | Card order | Held. |
| 2 | Reflective seam test | Held. None applies. |
| 2 | Docs | Held. `gatecli/doc.go:404-405` names no reader location, so the move falsifies nothing. The farm-wait bullet at `pattern/PATTERN-daemon-wakeups.md:81` still points at `gatecli/farmthrottle.go`, where that wait stays. |
| 2 | Card order | Held. The only test using a deleted symbol, `farmThrottlePath(broken.dir)` at `farmthrottle_test.go:111`, sits in `TestHubThrottle_FollowsTheRecordOfTheHubsFarmMachine`, which the card edits. The `.on()` calls at lines 88, 91 and 105 are `activeThrottle.on`, which stays. |
| 3 | Tier tag | Held. The moved test keeps `tiergate.Require(t, 1)`. |
| 3 | Docs | Held. `hubgeom/doc.go:29` ("the tellers … spawn nothing") is edited by the card. `beamcli/doc.go:16-17` stays true. |
| 3 | Card order | Held. The only callers of `setAutonomy` are `autonomySetCmd` and the deleted test. |
| 4 | Docs | **Broken.** `dobbyengine/doc.go:422-424` says `beam.gate_host` is read only through a closed list of lookups; card 4 adds a reader but lists `doc.go` under Extends. See finding 2. |
| 4 | `pattern/PATTERN-config-layers.md` | Held. The card extends its list of one-place readers. |
| 5 | Reflective seam test | Held. `TestInstallRequiredSeams` is edited by the card; the new export goes through the same seam check as `OriginRunStatus`. |
| 6 | Reflective seam test | Held. No reflective field-completeness test covers `anchorDeps` (`fabriccli`'s reflect uses are in the remove tests). `anchorFake.deps` is edited by the card. |
| 6 | Docs | **Broken.** `fabriccli/doc.go` (lines 132-142 of the file) lists what a move waits on and ends; it is under Uses, not Edit. See finding 3. |
| 7 | Reflective test | Held. `run_test.go:226`'s `reflect.DeepEqual` on `State` is in `TestRun`, which card 7 edits (its first subtest wants Outcomes). |
| 7 | Tier tag | Held. The new Linux-only tier1 file carries `//go:build linux` plus `tiergate.Require(t, 1)`, as `serve_linux_integration_test.go` does. |
| 7 | `pattern/PATTERN-daemon-wakeups.md:180` | Held. Card 7 edits the bullet. |
| 7 | `pattern/PATTERN-lym-files.md:83-84` | Held. It names the state file without listing its fields. |
| 7 | Card order | Held. The only caller of `seedHaltedRun` is `TestListHubs`, edited in the same card. |
| 8 | Docs and order | Held. The frame's header slot leaves `TestServer`'s `LayoutFrame` assertions (gone mark, `view.js` script, tile-0 `hx-get`, htmx meta) true. |
| 9 | Card order | **Broken.** Registering `farm` breaks `TestValidateLayouts`. See finding 1. |
| 9 | `TestValidateLayouts/ShippedTemplatePasses` | Held. One layout segment, `now`, still validates. |
| 10 | Docs and order | Held. `docs/hub-view.md` and `TestListHubs` are edited; it runs after card 7. |
| 11 | Card order | Held. The callers of `writePage`, `loadLayouts`, `serveStatic` and `spawnServer` are all in its Edit list; `TestRun` is edited. |

**Findings**

1. **BLOCKING** · class `design` · card `09-hubview-farm-panel`, `internal/hubview#panels`
   Card 9 adds `farm` to `panels()`, so the unknown-panel refusal lists `farm, gate-runs, hubs, inbox`. `TestValidateLayouts`'s case `{"UnknownPanel", …, "one of: gate-runs, hubs, inbox"}` checks that string with `strings.Contains` and then fails. Card 9 does not list the test, so it cannot pass its own tier0 gate.
   - Evidence: `internal/hubview/layout_test.go:50` and its assertion loop at lines 62-66; the sorted names in `layout.go:64-65`.
   - Fix: add `internal/hubview#TestValidateLayouts` to card 9's Edit list and change the expected text to `one of: farm, gate-runs, hubs, inbox`.

2. **LOW** · class `consistency` · card `04-dobbyengine-gate-host-overrides`, `internal/dobbyengine/doc.go`
   `doc.go` says `beam.gate_host` and the other per-task keys are "read only through LookupPullRequest, LookupLandNotice, LookupAutonomy, LookupRunWatch, LookupPlanAhead, LookupGateHost and LookupWithSource". `GateHostOverrides` is another reader, so that sentence must be rewritten. Card 4 lists `doc.go` under Extends, which is for additions only.
   - Evidence: `internal/dobbyengine/doc.go:422-424`.
   - Fix: move `internal/dobbyengine/doc.go` to Edit and name `GateHostOverrides`, as a reader of one place's own value, in that sentence.

3. **LOW** · class `consistency` · card `06-anchor-waits-for-view-actions`, `internal/fabriccli/doc.go`
   The package doc lists the move's refusals and says "A move ends the dobbies it must, sparing the push, sync and orch roles". Card 6 adds a wait for live `view-action` records before that end, but only edits `anchorCommand`'s help. `doc.go` sits under Uses, so it no longer describes the move fully.
   - Evidence: `internal/fabriccli/doc.go:132-142`.
   - Fix: move `internal/fabriccli/doc.go` from Uses to Edit and add one sentence on the wait for the hub view's actions of the owners the move ends.

**Tool calls**
- Searched the `fabriccli`, `hubview`, `viewcli` and `hubgeom` tests for reflect-based seam tests; the manifest did not cover reflective tests.
- Grepped the package docs (`fabriccli`, `gatecli`, `gateslot`, `beamcli`, `hubgeom`, `runproc`, `dobbyengine`) for text the cards change; the manifest held none of these docs.
- Grepped `PATTERN.md`, `pattern/` and `docs/` for moved symbols and hub view text; needed to find docs the cards falsify.
- Read `run_test.go`'s reflect use, `PATTERN-lym-files.md:80-90` and `dobbyengine/doc.go:418-428`; needed to judge the hits from the previous greps.
- Read `fabriccli/doc.go:123-150` and `gatecli/doc.go:400-416`, and listed the `gatecli` test files using the deleted symbols; needed for the card 6 and card 2 doc and test checks.
- Listed the tests in `gatecli/farmthrottle_test.go` that use the deleted symbols; needed to confirm card 2 edits every test it breaks.

I created no throwaway repository.
