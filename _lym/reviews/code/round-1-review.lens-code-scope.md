```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record.

**Decisions (the Goal points; the record has no `Added after Discussion` entries)**
- G1: `HEDDLE.md` shows each entry once. An entry whose target renders into several files gets one section naming every file it reaches, and its text appears there alone.
- G2: The "At a glance" table lists each entry on one row, its files named together.
- G3: What renders into each worktree file does not change.

**Changes and what they trace to**
- C1: Entries are grouped by the set of table rows they reach. This covers the `overviewPlace` struct (`targets`, `tableRows`, `object()`), the rewritten `overviewPlaces`, and the new `reachedTableRows` (`internal/heddleengine/overview.go:60-167`). It traces to G1 and G2.
- C2: `placeTitle` takes a list of targets and names them together through the new `joinedList`, as "`CLAUDE.local.md` and `AGENTS.override.md`" (`overview.go:169-193`). It traces to G1 and G2.
- C3: A shared `agents-prompt` entry gets one combined section and row (`placeTitle`, and `placeReach` for prompt sessions). It traces to G1, whose first bullet covers every entry, not only file entries.
- C4: `placeReach` takes a list of targets and names each distinct delivery once; `fileReach` is split out of it (`overview.go:207-235`). This is forced by C1, because a section for a set of targets needs one reach line.
- C5: `entrySummary` now takes `object bool`; `objectPlaceText` and `textPlaceText` read `place.object()` and `place.targets[0]` (`overview.go:262`, `:311`, `:325`). These are caller edits forced by C1's change to the struct.
- C6: The comments that C1 made stale are updated: the file header, the doc comments on `overviewText` and `overviewPlaces`, and the new line in `doc.go:42`. These edits are forced by C1.
- C7: `TestRenderOverview` gets the new expected row and section, the once-only counts and the absent-section checks (`overview_test.go:24-298`). This is a test edit forced by C1–C3.

**Decisions and the changes that build them**
- G1 is built by C1, C2 and C3.
- G2 is built by C1 and C2.
- G3 is kept by leaving the render paths alone. The diff touches only `overview.go`, `doc.go` and `overview_test.go`. `render.go`, `settings.go` and `target.go` are not in the diff (diff stat: 3 files). The shared helper `reachesFileTarget` (`target.go:139`) is called but not changed.

**Findings:** none. Every change traces to a Goal point or is forced by one that does. Every Goal point is built, and no `Pattern-Departure:` trailer is needed.

**Tool calls:** none; my inherited context held everything this lens needed.

**Throwaway repositories created:** none.
