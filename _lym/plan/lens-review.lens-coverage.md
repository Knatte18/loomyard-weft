```yaml
lens: coverage
outcome: reported
```

Coverage lens: I checked every decision, acceptance criterion and card branch for a test row that would fail if it broke.

1. **BLOCKING — D5, Card 7 (index row in the records push).** The index row never reaches the records commit the landing holds back. Card 7 writes the row before `LandLocally` and says the status commit "which card 1 makes stage the kept directory" carries it. But `LandLocally` → `recordHeldLanding` → `commitRunStatus` commits a pathspec holding only `shedrun.StatusRel(l, shedrun.SelfRunID)`, not `statusCommitPathspec`. So `_lym/kept/index-row.json` is not in that commit, and card 7's integration row "the row is in the records commit" fails. No card lists `internal/loomcli#commitRunStatus` or `recordHeldLanding`. Evidence: `internal/loomcli/landingdeps.go:1068-1071` and `:1140`.

2. **MEDIUM — D2/D3/D4 archive-tag criterion.** The criterion "a kept file written after the run's last records commit is present in the archive tag that teardown makes" has no test. The overview's Shared Decisions argue it holds because teardown commits uncommitted records, and no card plans a row that reaches it. Evidence: `_lym/plan/00-overview.md:32`; decision record criterion at `decision-record.md:217`.

3. **MEDIUM — D3, Card 3 (killed-write criterion).** The killed-write row passes whatever the copy order is. It blocks the *record* copy path and then asserts that the record copy names no done ask missing its report. If the code wrote the record copy first, that write would fail and leave no record copy, so the assertion still holds. A row that blocks the *report* copy path would catch a reversed order. Evidence: card 3's test list, fourth row.

4. **MEDIUM — D4, Card 4 ("turn given back").** The criterion "a copy made after the row's attempt record was removed or its turn given back" is only half covered. Only the removal case has a row; the escalate path that takes a turn back (`s.rec.Spent--`, `internal/landingshed/fixerrun.go:342`) has none.

5. **MEDIUM — D5, Card 7 (kept tip).** Two parts of `keepTaskTip` have no row:
   - "So a fixer commit made after a merge-in moves the kept tip" is a stated rule with no row asserting it.
   - The exception for a kept tip that is an ancestor of the parent is unreached, and so is the `earlier.TaskHead` / `UpToDate` variant. Only the `MergeCommit` case has a tier0 row.

6. **MEDIUM — D5, Card 7 (batch landing).** `landPrefix`'s `settleLanding(own)` is reached by no row. A run that lands as a batch member or leader gets no index-row assertion; both tier0 and tier1 rows cover single landings only. Evidence: card 7's call sites and both test lists.

7. **MEDIUM — D5, Card 7 (`landHeld` own commit).** The branch where `ownLandingCommit` answers own and is passed to `settleLanding` has no row.

8. **MEDIUM — D5, Card 7 (row fields).** Several index-row fields go unasserted:
   - The drift verdict mapping (absent when `ScopeFound` is false; otherwise `off`, `deferred`, `not run`, `passed` or `failed`) is asserted by no row, although D5 lists the drift verdict as a row field.
   - The handle, title and recipe fields are asserted by no row either; the plain landing row checks only commit, time, parent branch and kept paths.

9. **LOW — D6, Card 9 (refusals).** Two refusal branches have no row:
   - The refusal of a dir that *holds* the cwd: only "the current directory" has a row, while D6 rule 2 refuses both.
   - The CLI refusal of `--extract` or `--tag` without `--slug`.

10. **LOW — D6, Card 9 (failed rename).** "A failed rename after the removal leaves dir absent" has no row; it is the criterion's own named exception.

11. **LOW — Card 3 (unreached branches).** An empty `Kept` copying and seeding nothing has no row, and neither does "a report copy whose bytes already stand is not rewritten".

12. **LOW — Card 4 (unreached branches).** An absent report, an empty `KeptDir` and a failed copy (logged, verdict unchanged) have no rows.

13. **LOW — Card 7 (`LandingNotFound`).** The settle answering `LandingNotFound` has no tier0 row; card 6's `TestFindLanding` covers only the search itself.

14. **LOW — D1, Card 1 (temp-file criterion).** The `.tmp-*` criterion is checked through a records commit of `_lym` in the weft exclude test, not through `statusCommitPathspec`'s commit or `PathsOutsideRunRecords`. The "not reported as dirty" half is asserted only as `git status`, not as a dirty path outside run records.

Tool calls: none.
