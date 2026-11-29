```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I list what calls, reads, asserts or documents it, and whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered**

1. **`BeamModes` drops `HubWide` and gains `Machine`, `Hub`, `WindowPlacement` and `MaxRuns`.**
   - Users: the reader `hubgeom.BeamModes`, the render in `boardengine/beammodes.go`, `TestBeamModes` and `TestRenderToDisk_ReadsTheInstalledBeamModes`.
   - A repo-wide search finds no other user of `.HubWide` on `BeamModes`. Every other `HubWide` hit is the unrelated configreg/configengine flag.
   - Covered.
2. **The `Hub-wide default` line is replaced by a `## Settings` section, and `modeHeader` is removed.**
   - Searched for `Hub-wide default`, `modeHeader` and `hubWideSourceText` across Go and markdown: nothing stale is left.
   - `docs/overview.md:492-495` was updated. `boardengine/doc.go` and `hubgeom/doc.go` were updated.
   - Covered.
3. **The mode-line text and shape changed: the unread text is now `Settings not read on this machine`, and README sections use a short line.**
   - Docs: `boardengine/doc.go` was updated.
   - `pattern/PATTERN-config-layers.md:135-137` still holds: "board files show ... through the same lookup" and "A beam whose worktree is not on the rendering machine shows no value". Every cell shows "not read on this machine", which is still no value.
   - The old test assertions were dropped; that is item 11.
   - Covered.
4. **Queue cell now numbers in start order or reads `after …`; `afterCell` is split into `unmetHandles`.**
   - Readers: the wait table in `render.go:697`, `noteTable`, and `view.go:216`. The view still reads `b.queue`, so `lym board list` and the viewer page keep the release place.
   - Docs: `boardengine/doc.go:251-256` and `docs/overview.md:495` were updated.
   - Other docs naming the column: none.
   - Covered.
5. **New exported constants `dobbyengine.MaxRunsKey`, `desktophook.WindowPlacementKey`, `gateslot.SlotsKey` and `boardengine.DefaultRecipeKey`.**
   - Every in-package literal use is replaced: `ConfigSpec` categories, the `LoadConfig` checks and the `decodeConfig` message.
   - Covered.
6. **New `hubgeom.BoardSettingKeys`.**
   - Its caller is `configcli.touchesBoardSetting`.
   - Its keys line up with what `hubgeom.BeamModes` reads, and the board module's `default_recipe` is read through `Outputs.DefaultRecipe`.
   - `configcli/doc.go` and `hubgeom/doc.go` name it.
   - Covered.
7. **New warning messages in `hubgeom/beammodes.go` that name config keys.**
   - They fall under `PATTERN-config-key-names`.
   - **Not covered**: see finding 1.
8. **`configcli` now re-renders after a successful write (`runConfig`, `runMenu`, and the new `configDirs.afterWrite` field).**
   - `configcli/doc.go:68-72` was updated.
   - The verb's `Long` help text (`buildConfigLong`) does not mention the re-render. It is help prose, not a rule doc, so no finding.
   - `reconcile` is not wired. That is a scope or correctness question for the other lenses.
9. **`readBeamSettings`, `readBeamSetting` and the new `readMaxRuns` read through the per-task lookup and `configengine.TopLevelValue`.**
   - `PATTERN-config-layers` "Per-task beam settings" (`pattern/PATTERN-config-layers.md:125-137`) holds:
     - the window placement goes through `LookupWithSource`;
     - `max_runs` is not a per-task key and is read with `dobbyengine.LoadConfig` plus `configengine.TopLevelValue`, both configengine/dobbyengine APIs.
   - Covered.
10. **Commit messages and departures.**
    - No `Pattern-Departure:` trailer.
    - No `Root-Cause:` trailer. The entry is framed as an "Idea" and a "Build", not a bug fix, so none is owed.
    - One `Loosened-Check:` trailer, on 4b5cd863b: see finding 2.
    - Declared PATTERN changes: the directive declares none, so nothing to check.
11. **Removed test `TestRenderToDisk_ShowsTheInstalledBeamModes`.**
    - It is renamed, and the README and project-file line assertions are removed. Its new limits are the trailer's subject (finding 2).

**Findings**

1. **BLOCKING · design** · `internal/hubgeom/beammodes.go:208,215,229,240`
   - Four new `logger.Warn` messages hard-code the full key names `beam.max_runs`, `desktop.window_placement` and `gate.slots` as string literals.
   - `PATTERN-config-key-names` requires a key named in a message to be "rendered in Go by `configengine`'s one key-name helper from named constants".
   - The constants exist (`dobbyengine.MaxRunsKey`, `desktophook.WindowPlacementKey`, `gateslot.SlotsKey`), so each message should use `configengine.KeyName(&lt;module&gt;, &lt;Key&gt;)`.
   - `internal/configreg/keynames_enforcement_test.go:259-285` flags only bare names, so the gate does not catch these.
   - Evidence: `beammodes.go:208` `"hubgeom: beam.max_runs did not read, ..."`; `PATTERN.md:21`.
2. **LOW · consistency** · commit 4b5cd863b's `Loosened-Check:` trailer, on `internal/boardengine/beammodes_test.go`
   - The trailer names the dropped README and project-file line assertions.
   - Its cause, "no longer rendered, and the rendered board layout carries no test", is a rationale, not a measured cause, which the rubric's "Loosened checks" bullet requires.
   - Some dropped assertions pinned behaviour this diff keeps, such as `sourceText` naming a beam's handle or a slug, and bold versus italic. No replacement test holds them.
   - Evidence: the `git log` output for 4b5cd863b; diff 002 lines 375-531.

**Tool calls**

- Searched Go and markdown for `HubWide`, `Hub-wide default`, `modeHeader`, the old test name and the unread texts. The removed names' remaining readers were not in my context.
- Searched docs for the Queue column wording and for literal full key names in `hubgeom` and `configcli`. The docs describing the changed output were not in my context.
- Searched for literal key names in the new messages, for mode-line docs, and for how the key-name enforcement test scans literals. I needed the message sites and the test's reach.
- Checked whether `boardView.queue` still has readers, and the configcli test package. I needed to know whether the field went dead after `queueCell` stopped using it.
