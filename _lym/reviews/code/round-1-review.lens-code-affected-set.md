```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each thing the diff changes, I list what reads or describes it, whether the diff kept that in step, and the findings.

**Per change: the affected set, covered or not**

- **Grid cap removed (`Capacity`, `GridFor`).**
  - `TestCapacityAndGrid`, `planner.go` doc, `kwinplace/doc.go`, change description: covered.
  - `internal/desktophook/template.yaml:6-7`: **not covered**. It still says "at most 5" and "at most 2".
- **Only the hub's windows count (`hubWindowsOn`, `otherWindows`, `gridOrder`, `hubWindowIDs`).**
  - `TestPlan` rows, retile tests (fixtures reseeded), `reedcli/retile.go` Long text, the `Retile` doc comment: covered.
  - `internal/kwinplace/doc.go:59`: **not covered**. It still says "That desktop's other windows follow as they stand".
- **Places entry gains `homeName` and `homeNumber`; `homeIn`, `setHome`, `ReportUpdate.Desktops`.**
  - `Entry` doc, `updatePlaces` doc, `recordRetiled` doc, `kwinplace/doc.go`, `TestUpdatePlaces_HomesFollowTheirDesktops`: covered.
  - The places file is a never-tracked cache, so no other reader exists in the repository.
- **New `desktops.js`, `DesktopsScript`, `Runner.CreateDesktops`, `Flow.CreateDesktops`, `Placement.Create`.**
  - `scripts.go` embed, `scripts_test.go` header, the flow harness, the contract test, `flow.go`'s `Flow` doc: covered.
- **Retry (`transientError`, `placeAttempts`, `retryPause`) and the shared `parentDeadline`.**
  - `Place` doc, `kwinplace/doc.go`, flow tests limited to one attempt: covered.
- **`StandInAnchor`.**
  - `kwinplace/doc.go` parent-wait paragraph, `TestStandInAnchor`: covered.
- **New hidden verb `watch-window` (`WatchVerbName`, `WatchPrimeFlag`, `watchWindowCmd`).**
  - `reedcli/cli.go` pre-run skip list and its comment, `reedcli/doc.go`, `placewindowchild.go` header, `AddCommand`: covered.
  - The cobra tree walk in `cmd/lym/clitree_test.go` checks the verb by itself: `Short`, the internal audience annotation, and the required flags `Use` names.
  - `internal/reedcli/cli.go:3-4` file header: **not covered**. It still lists only "watchdog, switch, follow, button, window, place-window and retile".
- **New process role `RoleWindowWatch` under `HubOwner` (`SpawnWatch`).**
  - `record.go` const doc, `kwinplace/doc.go`, the `PATTERN-child-processes` rules (spawn logged, reaped, registered): covered.
  - `internal/runproc/doc.go:8-9`: **not covered**. It lists the hub's own roles as only `RoleSync`, `RoleSlackRelay` and `RoleBoardServer`.
  - `internal/runproc/end.go:87-100` (`EndSubject`, `subjectPassSpared`): not updated. The new hub-owned role is ended by a subject hand-over of the hub root, unlike the other hub-wide roles.
- **New unbounded wait in `watch.go`.**
  - `cmd/lym/daemonwakeups_test.go` list and the `pattern/PATTERN-daemon-wakeups.md` bullet: covered.
- **`docs/overview.md` package line for `internal/kwinplace`:** covered.
- **Declared PATTERN changes:** the directive declares none, so nothing to land.
- **Commit messages:**
  - The `Root-Cause:` trailer on 373dbfc names the over-count and the five-by-two cap, both of which the diff removes, and the missing retry, which the diff adds.
  - No `Pattern-Departure:` or `Loosened-Check:` trailers are present, and none is needed by this lens.

**Findings**

1. **MEDIUM · consistency · `internal/desktophook/template.yaml:6-7`**
   - The config template still says a grid has "at most 5" columns and "at most 2" rows. The diff removed both caps, and the added decision drops them.
   - Evidence: `template.yaml:6-7`; `planner.go:27-32`, where `Capacity` now has no `min(most, …)`.
   - Fix: drop both "at most" clauses. State that the grid is bounded only by the smallest tile, and that a desktop is full when one more window would need a smaller tile.
2. **LOW · consistency · `internal/kwinplace/doc.go:59`**
   - The package doc says a retile's grid holds the home desktop's "other windows … as they stand". Under the diff, only the hub's other windows take a zone; a window of no entry of the hub takes none.
   - Evidence: `kwinplace/doc.go:57-59`; `retile.go:118-119` (`Retile` doc) and `retile.go:383-391` (`otherWindows` filters on `hub`).
   - Fix: write "the hub's other windows there follow as they stand".
3. **LOW · consistency · `internal/reedcli/cli.go:3-4`**
   - The file header names the verbs that skip the pre-run resolution without `watch-window`. The diff adds `watch-window` to that skip list at `cli.go:168`.
   - Evidence: `reedcli/cli.go:3`; the diff of `cli.go` at line 168.
   - Fix: add `watch-window` to the list. Also adjust "None of them but retile resolves anything from the cwd", since `watch-window` resolves from its flags, not the cwd.
4. **LOW · consistency · `internal/runproc/doc.go:8-9`**
   - The package doc lists the hub's own roles as `RoleSync`, `RoleSlackRelay` and `RoleBoardServer`. The diff registers `RoleWindowWatch` under `HubOwner` too.
   - Evidence: `runproc/doc.go:9`; `record.go:61-63`; `kwinplace/child.go:57-59`.
   - Fix: add `RoleWindowWatch` to the list.
5. **LOW · design · `internal/runproc/end.go:87-100`**
   - `EndSubject` spares "the processes that serve the whole hub". The new hub-owned `window-watch` is missing from `subjectPassSpared`, so a hand-over of the hub root to another machine ends this machine's window watches.
   - Those windows stay open locally, and their desktops then keep stale grids when they close.
   - Evidence: `end.go:87-88,98-100`; `kwinplace/child.go:59`.
   - Fix: either add `RoleWindowWatch` to `subjectPassSpared` and to the doc line, or state in `SpawnWatch`'s doc that a hub hand-over ends the watch.

Tool calls:
1. `reedcli/cli.go:1-8`, a search for stale grid-cap wording, and the `min_tile` config sites. My context held `cli.go` only as diff hunks and had no search of docs or config for the removed caps.
2. `runproc/end.go:84-100`, the files naming `min_tile` or `window_placement`, and a search for "other windows" wording. My context lacked the `EndSubject` doc text and the config template locations.
3. `kwinplace/doc.go:55-62` and the two `template.yaml` tiling and placement entries. My context lacked the retile paragraph of the package doc and the template text.
