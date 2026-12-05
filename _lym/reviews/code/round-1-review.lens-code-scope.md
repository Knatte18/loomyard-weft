```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the board entry.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries, and the board entry's `## Idea` holds two goal points:
- **G1:** turn placement on for a window placed through the area. The alternative is to state in D13's place that placement stays off.
- **G2:** say how the live check, which needs Konsole and KDE, is run.

**Per change:**
- **C1, area file key.** `internal/areaengine/file.go` adds `WindowPlacementKey`, `defaultWindowPlacement` set to `same`, the `File.WindowPlacement` field, `PlacementMode` and the `validate` refusal. `internal/areaengine/doc.go` gains a line on the key. Traces to G1: it is the mode source that turns placement on by default.
- **C2, supervisor hands over the mode.** `inside.go` calls `wireHostExits(&cfg, file.PlacementMode())`. `hostexits.go` adds the `placement` parameter and the `--placement` argument. The `internal/areacli/doc.go` text changes with it. Traces to G1.
- **C3, placement child.** `placewindow.go` gains the required `--placement` flag. `hostPlacementRequest` takes the mode from the flag, drops the desktop template, `desktophook`, `beamsetting` and `yaml`, and no longer returns an error. `ModeFrom` names the area file. Traces to G1.
- **C4, tests.** The `file_test.go` round trip, the unknown-mode refusal row and the placement rows, plus the new `hostexits_test.go` arguments. Forced by C1 to C3.
- **C5, `docs/overview.md`.** The `window_placement` paragraph traces to G1 as a doc forced by C1. The hand-check steps (Plasma 6 Wayland, `lym reed window <worktree>` from a hub pane, the log under `logs`) trace to G2.

**Per decision:**
- **G1** is built by C1, C2 and C3, with C4 and part of C5 forced by them. The diff takes the "turn on" route, so D13 needs no restatement and no D13 change is expected.
- **G2** is built by C5's hand-check paragraph in `docs/overview.md`.

**Findings:**

1. **LOW, scope.** Location: `internal/areaengine/file.go:33-77` (`WindowPlacementKey`, `File.WindowPlacement`, `PlacementMode`, the `validate` branch).
   - **Summary:** the board entry asks to turn placement on for an area's window. The diff also adds an operator setting, a new area-file key taking `off`, `same` or `next`, which the entry does not ask for.
   - A fixed `same` for the area's window would meet G1. The key widens the area file's format, which older lym binaries refuse under `KnownFields(true)` (`file.go` `LoadFile`).
   - The handler may judge the key a reasonable completion of G1, since it lets the operator keep placement off. It is reported because no goal point licenses it.
   - Evidence: `_lym/discussion/decision-record.md` `## Goal` "Idea" line; `diff/003-internal-areaengine.diff` hunks at `file.go` `@@ -27` and `@@ -57`.

No other finding: every other change traces to G1 or G2 or is forced by one, and both goal points are built.

Tool calls: none. I created no throwaway repository.
