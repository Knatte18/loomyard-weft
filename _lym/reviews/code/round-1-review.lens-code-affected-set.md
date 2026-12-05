```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches, and whether the diff keeps each of those in step.

**Per change, the affected set and whether it is covered:**

1. **`ListLanded(src, only)` signature**
   - Its one production caller, `internal/reportcli/landed.go:129`, is updated. Covered.
   - Its test, `landed_test.go:135`, is updated. Covered.
   - `reportcli` `runsOfSlug` (`landed.go:188-211`) gets only that slug's runs now. Its "no archive tag" and "not an archive tag of the slug" refusals still hold, so the integration rows at `landed_integration_test.go:190-199` are unaffected. Covered.
   - The package doc at `doc.go:204-210` gains the one-slug sentences. Line 204 still opens with "lists every archive tag", but lines 208-210 qualify it. Covered.
   - The `reportcli` `Long` help, `reportcli/doc.go:8` and `docs/overview.md:334,947` describe the verb's flags and purpose, which did not change. Covered.
   - `pattern/PATTERN-pair-remote.md:157` says only that `lym report landed` reads archive tags. Covered.
2. **`Options.joinOnly` widened** (no batten index, no `readSources`, no `readOlderLabels`)
   - The `Options.joinOnly` field comment (`report.go:19-23`) is updated.
   - `judgeFreshness`'s doc (`landings.go:535`) already names `joinOnly`.
   - Not covered: the `readLandings` doc (`landings.go:127-130`), the `Compute` doc (`report.go:65-67`) and the `selectRuns` doc (`runs.go:140-142`). See finding 1.
   - Downstream readers of the unread fields: `markAbsentSegments` (`rounds.go:328`) sees a nil `Segments` map with an empty union and writes nothing. `computeOrchSettles`, `absentCounts` and `computeWeeks` read nil or empty fields without a write. The `LLMSteps` map is now set in the row literal (`runs.go:188`) and still replaced by `readRounds` (`rounds.go:262`), so `readLandings:143` writes to a non-nil map. The nil `batten` is reached only behind `!opts.joinOnly`. Covered.
3. **`firstTrailerPage` renamed to `firstHistoryPage`**
   - No remaining reference in any `.go`, `.md`, `.yaml` or `.tmpl` file. Covered.
4. **`taskCommitBelow` refactored and `walkTagHistory` / `opensPair` extracted**
   - The doc of `taskCommitBelow` is updated.
   - Its one caller, `joinExact` (`landings.go:329`), is unchanged in contract. Covered.
5. **`readSources` extracted** from `selectRuns`
   - Its one caller, `runs.go:193`. Covered.
6. **Repository rules**
   - PATTERN-sole-parsers: the new code reads the trailer through `fabricengine.TaskCommitOf` and the origin subject through `fabriclayout.OriginRecordSlug`. Covered.
   - PATTERN-fabric-boundary: `reportengine` already imported `fabricengine` in `landings.go`. Covered.
   - PATTERN-file-length: every touched file is under 1000 lines. Covered.
   - PATTERN-test-speed: the new rows are tier0 rows in the existing table test. Covered.
   - No declared PATTERN changes. Nothing to land.
7. **Commit messages**
   - The range has one commit, with a `Root-Cause:` trailer.
   - It carries no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: the diff loosens no existing assertion.

**Findings:**

1. **LOW, consistency.** `internal/reportengine/landings.go:127-130`, `internal/reportengine/report.go:65-67` and `internal/reportengine/runs.go:140-142`. These function docs still state behaviour that `joinOnly` now skips:
   - `readLandings` says a slug the board lacks "takes its labels from older board commits", but under `joinOnly` it no longer does (`landings.go:174-178`).
   - `Compute` says it "reads each run's sources", but under `joinOnly` it reads none (`report.go:87-93`, `runs.go:192`).
   - `selectRuns` says "Each run's batten source comes from batten", but `batten` is nil and unread under `joinOnly`.

   The diff noted `joinOnly` only on the `Options` field, while the existing `judgeFreshness` doc (`landings.go:535`) shows the package's way: name the `joinOnly` exception on each function it changes.

   Fix: add one clause per function doc naming the `joinOnly` exception, as `judgeFreshness`'s doc does.

Throwaway repositories created: none.

Tool calls:
- grep of `.go`/`.md`/`.yaml`/`.tmpl` files for references to `report landed`, `firstTrailerPage`, `readOlderLabels`, `joinOnly`, `ListLanded`, `taskCommitBelow` and "growing pages": the manifest held no search for docs or other callers outside `reportengine`.
- Read of `internal/reportengine/doc.go:150-260`: the manifest held only the diff hunk of the package doc, not its surrounding Landed-runs section.
- grep of `internal/reportcli/landed_integration_test.go` for its slug, reason and landing assertions: the integration test of the changed caller was not in the manifest.
