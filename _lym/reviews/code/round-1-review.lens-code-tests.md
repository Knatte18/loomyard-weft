```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test that would fail if it broke.

**Per behaviour, the test that pins it:**

1. **Queue cell numbers only released tasks no dependency holds, in start order, counted per parent** (`startPlacesOf`, `queueCell`): none. `queue_test.go` pins only `QueueOrder`, `QueuePositions` and `MoveInQueue`.
2. **Held task's Queue cell shows `after &lt;handles&gt;`**: none. This is board-file text, so a layout assertion is not owed. The data behind it is not prose and has no test either: which tasks get a start place, and the per-parent counting.
3. **README Settings section, mode-line split (README sections short, file headers carry four settings), unread texts, `(machine)` source**: none. All of this is human-read rendering, so no finding.
4. **Render asks the reader for open beams only, and renders after a failed read**: `TestRenderToDisk_ReadsTheInstalledBeamModes` (`internal/boardengine/beammodes_test.go`).
5. **`BeamModes` happy path**: `TestBeamModes` (`internal/hubgeom/beammodes_integration_test.go`). It pins root and beam autonomy and PR, a window placement of `""` taking the desktop placement with `MachineSubject`, the root's own window mode, `max_runs` from each worktree's own stack (hub-wide 5 vs beam 2), gate slots with the machine override, default profiles and the machine name.
6. **Per-cell failure isolation**: none. No row covers a failed gate, profiles, desktop or per-key beam read being marked `Unread` while the other values still read. Nor does any row cover a failed `TaskSettingChain` for the root marking three settings unread but keeping `MaxRuns`.
7. **`readMachineName` failure returns `""`**: none. It is hard to fake, so no finding.
8. **Config `--set` re-render, and a non-shown key leaving the board unrendered**: `TestConfigWriteRerendersTheBoard` (`internal/configcli/boardrefresh_integration_test.go`), desktop module only.
9. **`writtenKeys` top-level matching on dotted keys, the `--unset` path, and nil keys for an editor save**: none. Only `--set` of a top-level key is exercised.
10. **`BoardSettingKeys` names line up with each module's CLI name and key** (beam, gate, board, profiles): none beyond the desktop row. Changing `gateslot.SlotsKey`, `runprofile.DefaultsEntry` or the beam module name would pass every test.
11. **Menu `afterWrite` call after a saved edit**: none. No test references `afterWrite`.
12. **A failed re-render only warns and leaves exit 0**: none.
13. **Loosened-Check trailer cause**: out of this lens; left to the handler.

**Findings**

- MEDIUM · design · `internal/hubgeom/beammodes.go:readHubSettings/readBeamSetting/readDesktopPlacement/readRootMode` — The entry's "A failed read costs its own cell, not the whole section" has no test. No row makes one read fail and checks that only that value comes back `Unread`. Evidence: the `TestBeamModes` want table (`beammodes_integration_test.go` diff lines 347–374) holds only successful values, and a grep finds no `Unread` in any `_test.go`.
- MEDIUM · design · `internal/boardengine/render.go:startPlacesOf` — Start-order numbering is uncovered. A held task should get no place, counting runs per `ParentBeam` parent, and a front task comes first. Nothing fails if it numbers held tasks or counts across parents. The assertion is owed on the place data, not the layout. Evidence: render.go diff lines 641–658; `queue_test.go:150-160` covers only `QueuePositions`.
- MEDIUM · design · `internal/configcli/configcli.go:touchesBoardSetting/writtenKeys` and `internal/hubgeom/beammodes.go:BoardSettingKeys` — Only one module's key is driven, `desktop window_placement`. Four paths are untested:
  - a write of a key below a shown top-level key (`defaults.darn=…`);
  - `--unset`;
  - an editor save counting as every key;
  - the beam, gate, board and profiles rows of `BoardSettingKeys`.

  A mismatched module or key name in four of the five rows goes unnoticed. Evidence: `boardrefresh_integration_test.go:42-56`, configcli.go diff lines 119–165.
- LOW · design · `internal/configcli/menu.go:menu` — The menu's call of `dirs.afterWrite` after a successful `editOne`, and its skip on failure, have no test. Evidence: menu.go diff lines 224–229; a grep finds no `afterWrite` in tests.
- LOW · design · `internal/configcli/configcli.go:refreshBoardAfterWrite` — Nothing pins that a failed render only warns and the command still exits 0. Evidence: configcli.go diff lines 137–149.

Tool calls:
- One grep over `_test.go` files for Queue-cell, `afterWrite`, `writtenKeys`, `touchesBoardSetting`, `BoardSettingKeys` and `Unread`. The manifest listed no tests of the new symbols.
