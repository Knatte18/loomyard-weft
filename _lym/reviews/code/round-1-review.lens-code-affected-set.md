```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I found what calls, reads, asserts or describes it, and checked whether the diff left any of that wrong.

**Per change, the set found, covered or not**

1. **`readBoardHistory` renamed to `listBoardHistory`, and the board is now read lazily (`readNext`, `readRest`).**
   - Callers: `readLandings` (`landings.go:172`) is the only one. Covered.
   - Repo-wide search for `readBoardHistory` in `.go`, `.md`, `.yaml` and `.tmpl` files, excluding `_lym`, `.lym` and `.scratch`: no stale reference. Covered.
   - Type docs: `boardHistory` (`boardhistory.go:36-41`) describes the new `unread` field. `readOlderLabels` says "older than every commit listed" (`boardhistory.go:113`). Both covered.
   - Test `TestLandingJoiner_HoldsNoParsedBoard` (`landings_test.go:573`): the new `unread []gitrepo.LogCommit` field holds no `boardengine.Task`, and the `//lym:seam internal/gitrepo#LogCommit` marker already exists. Covered.
   - Package doc: `doc.go:100-106` restates the lazy read. Covered.
2. **`doneAfter` now also returns an error.**
   - Callers: `windowCommit` (`landings.go:513`) is the only one, and it passes the error on. No test calls it directly. Covered.
3. **`labelsAt` must now run after every listed commit is read.**
   - Readers: `slugsLackingLabels` (`landings.go:234`) runs only after `readRest` (`landings.go:179-182`). `assemble` (`landings.go:573`) runs only when `!joinOnly`, so also after `readRest`. Covered.
4. **`joinTime` now returns an error, and `windowCommit` and `mayClaim` are new.**
   - Callers: `readLandings` (`landings.go:175`) is the only one. Its doc (`landings.go:131-132`) and the `joinTime` doc (`landings.go:448-449`) are updated. Covered.
5. **`assemble` under `joinOnly`: no kind from labels, and no "no board commit holds an entry" finding.**
   - Readers of `Landing.Kind` under `joinOnly`: `judgeFreshness` skips judging under `joinOnly` (`landings.go:615`). `ListLanded` reads only `Tag`, `Commit` and `Committed` from each landing, and never reads `Report.Findings` (`landed.go:130-143`). Covered.
   - No test asserts a kind or that finding under `joinOnly`: a grep of the test files for `joinOnly`, `joinSlug`, `labelsAt`, `doneAfter`, `readNext`, `readRest` and `listBoardHistory` found none.
   - Docs: `doc.go:208` now says "no board labels". `Options.joinOnly` (`report.go:22-23`) is partly covered; see finding 1.
6. **New `Options.joinSlug`, set by `ListLanded`.**
   - Writer: `landed.go:110` is the only one.
   - `reportcli/landed.go:129` passes `slug` into `ListLanded`; no CLI change is needed.
   - Docs: `ListLanded` (`landed.go:67-68`), `doc.go:209-211` and `report.go:26-28`. Covered.
7. **Tests.** `TestListLanded` gains the field `unreadBoard` and one row. That adds no new top-level test, so no `testtiming` marker is needed.
8. **Repository rules.**
   - PATTERN-file-length: `landings.go` is 692 lines, `boardhistory.go` 248, `landed.go` 371 and `report.go` 112, all under 1000.
   - PATTERN-test-only-code: `readRest` and `readNext` are reached from production code.
   - PATTERN-sole-parsers: the board is still parsed only through `boardengine.ParseBoardTasks`.
   - The diff changes no stencils.
   - Declared PATTERN changes: the record declares none. Covered.
9. **Commit messages and trailers.** Commit `8f9e04d59` carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The diff loosens no existing assertion, so no trailer is needed. Covered.

**Findings**

1. **NIT** · class `consistency` · location `internal/reportengine/report.go:22`
   - Summary: the `Options.joinOnly` doc says "Every landing keeps the kind of no labels", but a landing no join maps keeps the kind `unmapped`. Only a mapped landing takes the kind of no labels.
   - Evidence: `landings.go:565` sets `Kind: LandingKindUnmapped`. `landings.go:571` sets `kindOfLabels(nil)` only inside `len(held) == 1`. The new `assemble` doc (`landings.go:559`) says it correctly: "a mapped landing takes the kind of no labels".
   - Fix: say "Every mapped landing keeps the kind of no labels".

No other member of the affected set is left wrong.

I created no throwaway repository.

Tool calls:
1. Grep of the docs and code for wording about the board history, `report.go:60-100`, and the slug paths in `reportcli/landed.go`: my context lacked the `Compute` doc and the CLI caller.
2. Grep of the tests for the changed symbols, and the `TestLandingJoiner_HoldsNoParsedBoard` seam list: to check whether any test asserts the changed behavior.
3. Repo-wide grep for a stale `readBoardHistory` or "read once" wording, plus `doc.go:90-145` and `doc.go:200-216`: my context had only the diff hunks of `doc.go`.
4. `wc -l` of the changed files and a grep for a file-length ratchet entry: to check PATTERN-file-length.
