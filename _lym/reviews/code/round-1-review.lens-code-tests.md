```yaml
lens: code-tests
outcome: reported
```

The code-tests lens checks that every behaviour the diff adds or changes has a test row that would fail if it broke. I found no findings: every behaviour has one.

**Per behaviour, the test that pins it:**
1. `childRecipeSupported` admits jacquard: `TestChildRecipeSupported`, row `{shedrun.RecipeJacquard, true}` (`internal/battencli/childrecipe_test.go:25`).
2. `unsupportedChildRecipeRefusal` names jacquard: `TestChildRecipeSupported`'s contains-loop now holds `shedrun.RecipeJacquard` (`childrecipe_test.go:49`). It would fail without the change, since the old text did not name jacquard.
3. `arbiterRecipeDescription`:
   - A PlanWrite recipe with no DiscussionWrite row is described as "from its stored decision record": `TestRecipeKeyedWiring`, row `Jacquard` (`internal/loomcli/recipekeyed_test.go:46`).
   - The branch that keeps "from discussion" for tapestry: row `Tapestry` (`recipekeyed_test.go:45`).
4. `runRecipes` includes jacquard, so a report selects a finalized jacquard run as a full run with its recipe: `TestCompute_SelectsRuns`, row "a finalized jacquard run is a full run carrying its recipe" (`internal/reportengine/runs_test.go:116`). The same shared list also gates:
   - the cost report's done-status fallback (`cost.go:152`), so that row fails if jacquard leaves the list;
   - the in-flight selection (`timing.go:291`);
   - `phaseMedians`.
5. Jacquard phase table:
   - The Jacquard block row and Record-Seed count under setup in both tables, with no finding.
   - Jacquard's medians hold a plan median and no discussion phase.
   - Tapestry's Discussion family still counts under discussion.
   - All pinned by `TestComputeTiming`, row "a jacquard run and a tapestry run count the Jacquard block row and Record-Seed under setup…" (`internal/reportengine/timing_test.go:709`).
6. Tapestry's Motif family still counts under discussion after the refactor that builds tapestry's table from jacquard's: the existing `TestComputeTiming` row "a tapestry run counts its Motif block row under discussion…" (`timing_test.go:425`).
7. `costCellRecipe`:
   - A tapestry run with `stored_record` true is keyed under jacquard, and one with false stays tapestry: `TestComputeCost`, row `ATapestryRunWithAStoredRecordCountsUnderJacquard` (`internal/reportengine/cost_test.go:169`).
   - The tapestry cell with the flag set stays empty: the same row, because the test asserts an exact cell count (`cost_test.go` comparison, `len(got.Cells) != len(tt.want)`).
8. `countedRecipes` in tokencount counts jacquard:
   - the `recipeList` assertions in `TestRecentRuns` (`tools/tokencount/count_test.go:518-523`);
   - the header and error strings in `TestRunReadsArchivedShedStatus` (`tools/tokencount/time_integration_test.go:255,269,276`).
9. `phaseMedianRows` gains jacquard rows in the timing markdown: no test, and exempt, since only a human reads that rendering.
10. Doc comments in `doc.go`, `runs.go`, `cost.go`, `timingspans.go` and tokencount's `main.go`: static prose, exempt.

**Findings:** none.

Tool calls:
1. Grepped `cost_test.go` for its row names and comparison, and `timing_test.go` for Motif rows. My context did not show how `TestComputeCost` compares cells, or whether an existing test pins tapestry's Motif family.
2. Read `cost_test.go:200-232`, its comparison lines, and `timing_test.go:415-445`. This confirmed the exact cell-count comparison, the existing stored-flag and cancelled-run rows, and the existing Motif timing row.
