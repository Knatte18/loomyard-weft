```yaml
lens: forced-edits
outcome: reported
```

Task: forced-edits review of the plan. For each change the cards make, I checked callers, tests, docs and registrations that no card lists, plus glyph and package spellings.

Findings:

1. **MEDIUM. Card 11 (D15): `writePage`, `loadLayouts` and `serveStatic` change signature but have no re-sign arrow and their callers are not listed.**
   - These three are package-level functions with no `Server` receiver. To read through `devFiles` they must take it as a parameter or become methods.
   - Card 11 lists them under `**Edit:**` without the arrow.
   - Callers the card leaves out:
     - `writePage` is called in `internal/hubview#Server.serveAuth` (server.go:203), `internal/hubview#Server.serveRoot` (pages.go:134), `internal/hubview#Server.lookupHub` (pages.go:161,167) and `internal/hubview#Server.serveHub` (pages.go:225).
     - `loadLayouts` is called in `internal/hubview#Server.serveStylesheet` (pages.go:325).
     - `serveStatic` is registered in `internal/hubview#NewServer` (server.go:110).
   - The rubric's "The re-sign arrow" and `caller-uncovered` both apply.

2. **MEDIUM. Card 11 (D15): the panels' templates are not covered by the dev-file source.**
   - The Intent says "the panels' templates … read through `devFiles`".
   - Each panel runs a package var template inside its own `Render`: `inboxTemplate` (inbox.go:64), `hubsTemplate` (hubspanel.go:33) and `gateRunsTemplate` (gateruns.go:179), plus card 9's farm template and card 8's header template.
   - Card 11 lists only `Server.servePanel`. It omits `internal/hubview#inboxPanel.Render`, `internal/hubview#hubsPanel.Render`, `internal/hubview#gateRunsPanel.Render`, `plan:internal/hubview#farmPanel.Render`, `plan:internal/hubview#Server.serveHeader` and `internal/hubview#PanelRequest`, which would carry the source.
   - `TestDevMode` checks only `frame.html`, so the gap goes untested.

3. **MEDIUM. Card 11: `State.Actions` is never written where actions begin and end.**
   - The Intent says the server rewrites `State.Actions` "whenever one begins or ends (`lifecycle.notes`)".
   - Begin and end happen in card 7's `plan:internal/hubview#lifecycle.begin` (and the end func it returns), `plan:internal/hubview#Server.runAction` and card 8's `plan:internal/hubview#Server.serveAutonomy`.
   - Card 11 lists none of these, and no `stateRecord` writer for `Actions`, so `awaitActionsAndEnd` would read a field nothing writes.

4. **LOW. Card 11: the header's dev mark has no data path.**
   - Card 11 edits `templates/header.html`.
   - The header's data struct is built in card 8's `plan:internal/hubview#Server.serveHeader`, which card 11 does not list.

5. **LOW. Cards 7, 8 and 11: `docs/hub-view.md`'s URL table and state-file row go stale.**
   - The URL table (docs/hub-view.md:56-67) lacks the new routes: `POST /h/<shortname>/a/<action>` and `POST /h/<shortname>/end` (card 7), `GET /h/<shortname>/header` and `POST /h/<shortname>/autonomy` (card 8), and `GET /dev/version` (card 11). No Intent says the table is updated.
   - The `state.json` row (docs/hub-view.md:20) does not name the `Outcomes` that card 7 adds. Card 11's row update names only the dev directory, the dev ports and the actions in flight.

6. **LOW. Card 4: the `PATTERN-config-layers` background does not list the new display reader.**
   - Card 4 adds `GateHostOverrides`, which reads one place's own `beam.gate_host`.
   - The background lists the display readers of per-task values and the one-place readers (pattern/PATTERN-config-layers.md:186-190: `OwnSettingDirs` "for a reader of one place alone", `hubgeom.BeamModes` with `LookupWithSource`).
   - No card edits `pattern/PATTERN-config-layers.md` to add the new reader beside them.

7. **LOW. Card 3: `internal/hubgeom/doc.go:29` says the package spawns nothing, and `SetAutonomy` now does.**
   - The line says "The tellers do I/O only for Board and run state … and spawn nothing", and the package doc's only stated spawn exceptions are the reconcile (doc.go:33) and `DobbyStart`.
   - `SetAutonomy` spawns a `lym config` child.
   - Card 3 lists the doc under `**Extends:**`. If the setter's sentence changes how the existing line reads, the doc belongs under `**Edit:**`.

8. **LOW. Shared Decisions and card 7: `hubview` gains `internal/lymcwd` as an indirect import.**
   - Card 7 makes `hubview` import `internal/runproc`, which imports `internal/lymcwd` (internal/runproc/record.go:16).
   - The rule "hubview never imports `internal/lymcwd`" therefore holds only for direct imports. The overview's wording ("never imports `internal/lymcwd`, `internal/hubgeom` or an engine package") should say direct imports, or the card should state that the indirect import is accepted.

Tool calls (each was for something my context lacked):
- `lym quarry resolve` on the plan's cited glyphs, plus a grep for `TaskSettingPlace`, `gateslot.LoadConfig`, `NewRepoHandles`, `SetOwners` and `CoalescePushBothAt`: to confirm the glyphs and the exports the cards name. All were found.
- A grep for CLI packages importing each other, references to the autonomy setter and its lock, role docs and anchor docs: to find forced edits elsewhere. Nothing beyond the findings above.
- A grep of the `cmd/lym` sandbox-coverage and CLI-tree tests for the `view` verbs: to check whether a new flag forces a registration. The `view` key is already exempted (cmd/lym/sandbox_coverage_test.go:95).
- A read of hubgeom's doc and test package, and of patterns naming hubgeom: to check card 3's move. This produced finding 7.
- A read of `pattern/PATTERN-config-layers.md:180-200`: to check card 4 against its reader list. This produced finding 6.
- A listing of selfexec's exports: to confirm `Watcher.Replaced` exists (selfexec.go:104) for card 7's `Options.Replaced`. It does, so no finding.
