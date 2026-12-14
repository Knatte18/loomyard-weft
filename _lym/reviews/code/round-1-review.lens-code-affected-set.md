```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: find what the diff's changes force outside the lines they touch.

**Per change, the affected set I found, and whether it is covered**

- **`HubRun.Rows` now read for every run whose task worktree is local, not only halted ones** (`internal/viewcli/runs.go:117`). Readers are `inbox.go:131` (halt rows, used only on halts), `inbox.go:299`, `actions.go:212/224/372` and `inbox_test.go:136`. Covered: the inbox still offers rows on halts alone.
- **`readRows` renamed to `readRecipe`, now also returning the recipe.** Callers are `viewcli/runs.go:117` and `viewcli/records.go:58`. No other callers; the `readRows` matches elsewhere are a different test helper in `claudeengine`. Covered.
- **Worktree-absent refusal moved into the `worktreeAbsentRefusal` constant.** No test or doc asserts the old inline string. Covered.
- **New action keys `run-pause`, `run-resume`, `run-goto`, `run-decision` and `run-cancel`.** The docs action table and `docs/hub-view.md` "Actions" intro are updated, and `TestCheckRunAction` covers them. Covered.
- **New panel names.** `layout_test.go` (the UnknownPanel row) and the `docs/hub-view.md` panel table are updated. Covered.
- **Shipped `template.yaml` gains the Runs layout.** `layout_test.go` was updated, and the change is not loosened. The `docs/hub-view.md` "shipped `Runs` layout" line was added. Covered.
- **Header counts changed from `&lt;span&gt;` to `&lt;a href&gt;`.** The tests that assert `&lt;span class="state-…"&gt;` (`inbox_test.go:284`, `viewcli/hubs_test.go:177`) render the hubs panel through `hubs.html`, which the diff leaves alone. No header test asserts the old markup. Covered.
- **The inbox's run name is a link on notices and asking sessions.** `docs/hub-view.md` was updated. Covered.
- **New `Hub.ReadRecords` field.** It is wired in both `viewcli/hubs.go` builders, and `hubview/doc.go` is updated. The `viewcli` package doc is **not** updated (finding 2).
- **goldmark added to `go.mod` and `go.sum`.** It is a direct requirement. Covered.
- **New record keys and filenames in `viewcli/records.go`.** These are judged against PATTERN-sole-parsers and PATTERN-code-conventions. **Not covered** (finding 1).
- **Commit messages.** No `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers, and none needed. No declared PATTERN changes. Covered.

**Findings**

1. **BLOCKING · design** · `internal/viewcli/records.go:191,227-237,303,310`
   - **Problem:** the record keys and the round filename shape are retyped as literals instead of coming from their owners.
   - **The literals:** `"discussion/decision-record.md"`, `"discussion/support-log.md"`, `"landing/summary.md"` and `"reviews/"+subdir`, plus the `^round-(\d+)-review\.md$` regex.
   - **Owners:**
     - `internal/summaryparser/summary.go:18` (`FileName`) is the sole declarer of the summary filename in production code, per `pattern/PATTERN-sole-parsers.md` under "Summary format".
     - `internal/loomengine/config.go:38,43,65,154,169` owns the discussion, landing and reviews directory segments and the two discussion filenames.
     - `internal/shedadapters/burler.go:49` (`ParseRoundReviewName`) owns the round filename shape. Its version also rejects round 0 and zero-padded tokens, which the new regex accepts.
   - **Rules broken:** PATTERN-sole-parsers, and PATTERN-code-conventions ("a name or path that can go stale is one named constant").
   - **Fix:** derive each key from the owner's path, for example the path relative to `_lym`, and use `shedadapters.ParseRoundReviewName`.

2. **LOW · consistency** · `internal/viewcli/doc.go:7-8`
   - **Problem:** the package doc still says each hub's reader returns "a run's state and row, and its halt, parent asks, dobby notices, pull request and asking sessions".
   - **What it omits:** the history, recipe, beam and resume refusal the diff now reads, and the new per-run records reader that `records.go` adds.
   - **Evidence:** `doc.go:7-8` against the diff's `viewcli/runs.go` header and `viewcli/hubs.go:131,140`.

Tool calls:
1. Grepped `.Rows`, `readRows`/`readRecipe`, the not-on-this-machine message, state-count markup in tests, template tests, and read the `viewcli` file list and `doc.go`. My context lacked the callers and tests of these changed outputs and the `viewcli` package doc.
2. Read the `state-` markup in templates, the `inbox_test`/`hubs_test` assertions, the `summaryparser` constants, the `loomengine` dir names and the docs Actions table. I needed to tell whether the asserted markup came from the header, and which package owns each filename.
3. Grepped the owners of the `decision-record.md`/`support-log.md` literals and read `loomengine/config.go:150-172`. My context lacked who declares the discussion filenames.

I created no throwaway repository.
