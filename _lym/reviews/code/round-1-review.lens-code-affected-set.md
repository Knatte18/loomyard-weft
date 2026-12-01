```yaml
lens: code-affected-set
outcome: reported
```

Lens task: code-affected-set — check what the diff's changes force outside the lines it touches.

**Per change: the affected set, covered or not**

- **`Geometry.ListingPath` and `ListingFileName`** (dobbyengine/geometry.go, hubgeom/dobbygeom.go)
  - `hubgeom.DobbyGeometry` sets it: covered.
  - Test harnesses: `passes_test` sets it by hand; the integration test uses `DobbyGeometry`. Covered.
  - Path naming: the name joins `DobbyBeamDir`, so `lymdirs` still names `.lym`. Covered.
  - `pattern/PATTERN-lym-files.md:20-26` lists the dobby's `.lym` caches by name, `beam/state.json` among them. `beam/listing.json` is missing: **not covered (LOW)**.
- **`Listing` record and `ReadListing`/`recordListing`** (listing.go)
  - Writes go through `internal/state.WriteJSON` and reads through `state.ReadJSON`, which accepts unknown keys. That satisfies PATTERN-tolerant-records: covered.
  - The `dobbyengine/doc.go` passes list gains a bullet, covered. A placement problem in that list goes to the handler or the docs lens.
- **`ViewRun` new JSON fields** `push_owed`, `push_owed_error`, `code_tip_owed`, `code_tip_machine`
  - `BuildView` (view.go:159) fills them, and `DobbyRunCells.Of` reads them through `runOwes`: covered.
  - `overviewdobby.go:51-75` and `DobbyLines` take the lines and need no change: covered.
  - `lym beam status` puts `View` straight into its JSON (`beamcli/cli.go:326`), so the fields show there.
  - The `beam status` Long help (`beamcli/cli.go:340-343`) lists what each run carries: "state, stage, time in the stage, last pass and whether it owes a landing notice". It doesn't mention the owed push or code tip: **not covered (LOW)**.
  - README.md:95 and orch-role.md:501 describe beam status only in general terms and stay true: covered.
- **Removed `DobbyRunCells.verdict` seam and `owes` method, added `runOwes`**
  - The test seams `actVerdict` and `cells.verdict` are removed from overview_test.go, and no other reference remains: covered.
- **`DobbyViewReader.Read` now acts on no run**
  - Both callers are covered: the overview (overview.go:612) and `beamcli readDobbyView` (cli.go:445).
  - The `beam status` help says "It starts and changes nothing" (cli.go:356). The diff now makes that true: covered.
  - `HubSlots` and `DobbyTasks` call neither `DobbyRuns` nor `restartPusher`: covered.
  - The battencli/cli.go file-header comment is updated: covered.
  - `docs/research/hub-services-cpu-profile.md:123-129` still describes the overview as starting pushers and judging every run. That is a measurement report, and the figures rule belongs to the handler.
- **`DobbyRunsOf` split into `dobbyRunViews` with `runActs`, plus `readDobbyRuns`**
  - `beamcli/dobbydeps.go:448,455` and `ownerarchive.go:33` keep the acting path, so behaviour is unchanged: covered.
- **Commit messages and departures**: no `Pattern-Departure:` trailer in the range. The directive declares no PATTERN changes, so nothing has to land: covered.

**Findings**

1. LOW · consistency · `pattern/PATTERN-lym-files.md:23`
   The background's list of the `.lym` caches names the dobby's `beam/state.json` but not the new `beam/listing.json` this diff adds as a cache.
   Evidence: `pattern/PATTERN-lym-files.md:20-26`; `internal/dobbyengine/geometry.go` (`ListingFileName = "listing.json"`).
2. LOW · consistency · `internal/beamcli/cli.go:340`
   The `lym beam status` Long help lists each run's fields, but not the owed push and missing code tip the structured view now carries (`push_owed`, `push_owed_error`, `code_tip_owed`, `code_tip_machine`).
   Evidence: `internal/beamcli/cli.go:340-343`, `internal/beamcli/cli.go:326`, `internal/dobbyengine/view.go` ViewRun fields.

**Tool calls**
- Read `pattern/PATTERN-lym-files.md`, `pattern/PATTERN-tolerant-records.md` and a grep of specs and docs for status-view keys: the manifest held no pattern background or spec text.
- Read `PATTERN-lym-files.md:15-35`, plus README, orch-role and battencli help mentions of beam status and the overview: needed the cache enumeration and the docs' statements.
- Read the `beam status` help and type definitions in `beamcli/cli.go:311-372` and status mentions in `beamcli/doc.go`: the manifest held only `cli.go:400-470`.
- Grepped `HubSlots` for acting calls and found every consumer of `View.Runs`: needed to confirm no other read in a poll still acts and that every `ViewRun` consumer was covered.
