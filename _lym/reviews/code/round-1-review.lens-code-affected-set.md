```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what calls, reads, asserts or documents it, and checked whether the diff updated it.

**Per change, the set found and whether it is covered**

- **Socket move: `creelengine.SocketName` becomes `SocketDirName`, `hubgeom.CreelSocketPath` and `MakeCreelSocketDir` are new.**
  - Callers: `hubgeom.CreelGeometry` and the `hubgeom_test` rows are covered.
  - Tests that bind a daemon or listener: battencli, beamcli, loomcli, orchcli, reedcli, the creelcli `cli_test` and `smoke_helpers_test` all gained `MakeCreelSocketDir`. Covered.
  - `creelengine/doc.go` and `pattern/PATTERN-lym-files.md` are updated. Covered.
  - `docs/research/**` and `docs/research/loom/lym-state-map-2026-11-15.md:187` still name the old path. These are dated research snapshots, so they are exempt.
  - `internal/lymtemp/doc.go` does not name the creel socket. Nothing to change.
  - `hubgeom/slackgeom.go:38` calls `CreelGeometry(hubPath, "")`. Not covered; see finding 1.
- **`HubDirectory` interface gains `Startable`.** Its implementers are `creelcli/hubdirectory.go:139` and `testkit/creelfake/hubs.go:187`; both are covered, and grep finds no other. Its consumer is `outbound.go:345`, also covered.
- **`HubDirectory.RepositoryName` and `Geometry` now read an area hub's registry entry.** The interface doc at `creelengine/hubs.go:34` is not updated; see finding 2.
- **hubregistry API: free functions `Record`, `Lookup` and `Live` become `Records` methods plus `Open` and `HubDir`.**
  - Production callers: creelcli `hubdirectory` and `hubsverb`, machinecli `hubs`, reedcli `retile`, slackcli `wiring`, and `export_test`. All are updated.
  - Test callers: `sweep_integration_test`, `retile_test`, `wiring_geometry_test`, `cli_test`, `hubdirectory_test` and `repository_test`. All are updated.
- **`Live` now also lists area hubs from the area registry.**
  - Readers: machinecli `liveHubEntries` and `lookupHub` (the summary defers skipping area hubs to the core part), reedcli `otherHubBoltDirsIn` (reads only the Bolt dirs, so harmless), creelcli `hubs`.
  - slackcli `liveHubGeometries` → `SlackGeometry` → `CreelGeometry` is not covered; see finding 1.
- **The machine record moves to `<state>/hubs/hubs.json`.**
  - Covered: `docs/overview.md`, `hubregistry/doc.go`, `creelcli/doc.go`, and the slackcli and reedcli tests that point at `HubDir`.
  - Not covered: the comments at `machinecli/hubs.go:19,42,55` and `slackcli/wiring.go:148,153` still describe "the machine record in dir" or "the machine record of hubs". The reader now spans the hub directory and the area registry. See finding 3.
- **The refusal text changes from "the machine record of hubs %s" to "the record of hubs %s".** The asserting tests are `slackcli/wiring_geometry_test.go`, which is updated, and the creelcli and hubregistry tests, which match on the path and "way forward" and still hold. Covered.
- **New `Entry` fields `socket_path` and `repository` (omitempty).** Older binaries keep reading the file, and nothing in the repository refuses unknown keys. Covered.
- **New `Options.OtherArea`, `Options.LockWait` and `PlacementLockWait`.** The only production setter is creelcli `serveDaemon`; the test setter is the `server_test` rig. Covered.
- **PATTERN backgrounds (D17).**
  - `PATTERN-agent-addressing`'s Across hubs rule carries the area-registry repository rule. Landed.
  - `PATTERN-lym-files`' creel socket sentence names `creel/<shortname>-<h>/creel.sock` as an unprefixed entry `Root.Sweep` never touches. Landed.
  - The one-liners in `PATTERN.md` need no change. The directive declares no other PATTERN change.
- **Commit messages.** Nothing in the range carries `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:`, and nothing in the diff needs one. No finding.
- **Stencils.** None changed. Not applicable.

**Findings**

1. MEDIUM, design. Location: `internal/slackcli/wiring.go:164` (with `internal/hubgeom/slackgeom.go:38`).
   - `liveHubGeometries` now receives area hubs from `records.Live()` and builds each one's geometry through `SlackGeometry` → `CreelGeometry`, which reads the hub's Bolt shortname file. D8 says an area hub is never resolved through that file.
   - An area hub whose Bolt record is absent or reads another shortname makes the whole slack relay list fail.
   - The callee was not adapted to the new `Live` contract.
   - Evidence: `slackgeom.go:38` `creel, err := CreelGeometry(hubPath, "")`; `wiring.go:164-167` returns the error for the whole list; `hubregistry.go` `Live` prepends `AreaHubs()`.
2. LOW, consistency. Location: `internal/creelengine/hubs.go:34`.
   - The interface doc still says `RepositoryName` is "read from that hub's origin remote". The diff makes the implementation take an area hub's repository, and inside an area every hub's, from its record.
   - The `Geometry` doc (line 24) also says nothing of record-sourced geometry.
   - Evidence: `hubs.go:34`; `creelcli/hubdirectory.go:146-160`.
3. NIT, consistency. Location: `internal/machinecli/hubs.go:19,42,55` and `internal/slackcli/wiring.go:148,153`.
   - Comments and error texts still say the reader is "the machine record (in dir)". It now reads the machine record and the area registry under `HubDir(dir)`, and the diff already rewrote the neighbouring messages (`hubs.go:28,37`, `wiring.go:161`) to "the records of hubs".
   - Evidence: grep output for those lines.

**Tool calls**

- Grep of `creelengine/hubs.go:15-40` and of stale socket-name and "machine record" mentions across `internal`, `docs/overview.md` and `pattern`. My context lacked the interface docs and the comment sites outside the diff.
- Read of `hubgeom.SlackGeometry` and the creel mentions in `lymtemp/doc.go`. That is one hop from slackcli's `Live` caller, and my context lacked its body.
