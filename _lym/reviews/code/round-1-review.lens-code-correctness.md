```yaml
lens: code-correctness
outcome: reported
```

Task: run each function and branch the diff changes on concrete inputs (code-correctness lens).

**Functions and branches run, and the verdict for each:**

- `childRecipeSupported` (`internal/battencli/wire.go:610`):
  - `"jacquard"` → true. Correct.
  - `""` and `"no-such-recipe"` → false. Correct; that matches the base code.
- `unsupportedChildRecipeRefusal` (`wire.go:616`): I counted the verbs against the arguments.
  - The first list has 8 `%q` and gets 8 constants. The second has 7 `%q` plus "or empty" and gets 7 constants. Then one `%q` for pawl and one for `recipe`.
  - That is 17 `%q` for 17 arguments after `%w`, so it formats without a misaligned recipe. Correct.
- `arbiterRecipeDescription`, PlanWrite branch (`internal/loomcli/arbiterprompt.go:49-55`):
  - jacquard has `PlanWrite` and no `DiscussionWrite`, so the origin is "its stored decision record". Correct.
  - tapestry: `HasEngine` reads `parseEmbeddedRecipe`, whose Producers are the expanded rows (`loomrecipe/recipekeys.go:35-41`). Discussion-Write comes in through the Motif block, so the origin is "discussion". Correct.
  - `""` reads as tapestry, so "discussion" and the label "tapestry". Correct.
  - An unknown recipe: `HasEngine` errors, `recipeHasEngine` falls back to tapestry for both checks, so "discussion" with the unknown name as the label. That matches the pre-diff fallback. Correct.
- `costCellRecipe` (`internal/reportengine/cost.go:191-196`):
  - `{tapestry, true}` → jacquard.
  - `{tapestry, false}` → tapestry.
  - `{jacquard, false/true}` → jacquard.
  - `{darn, true}` → darn.
  - `{"", false}` → `""`.
  - All correct; profile and flag are untouched in the key at `cost.go:165`.
- `ComputeCost` landed test (`cost.go:152`) on a jacquard run: jacquard is now in `runRecipes`, so landed means `landed.json` is present. A jacquard run with no `landed.json` is skipped instead of read through `terminalRowDone`. Correct for a recipe with a Finalize row.
- The cost sort with recipe jacquard &lt; tapestry gives the order the test expects (jacquard cell first). Correct.
- `tapestryPhaseTable` / `jacquardPhaseTable` (`timingspans.go:39-57`): each call builds fresh `exact` and `families` maps. Mutating the copy for tapestry does not leak Discussion or Motif into jacquard's table. Correct.
- `childRowPhase` on the new rows:
  - `Record-Seed`: the exact lookup runs before the family lookup, so it maps to setup rather than to family "Record". Correct.
  - `Jacquard` → setup under both tables; `Motif` → discussion only under tapestry.
  - A Discussion row in a jacquard run → other plus a finding. jacquard holds none.
  - A jacquard run re-seeded as tapestry is read with tapestry's table, which covers every row. Correct.
- `recipePhases(jacquard)` holds no discussion phase, so `phaseMedians` and `phaseMedianRows` list jacquard after tapestry with its own medians. Correct.
- Timing in-flight selection (`timing.go:291`) and `readLoomRecords` (`runs.go:266`) now take jacquard seeds and still require a Finalize entry for a full run. Correct.
- `recipeList` (`tools/tokencount/shed.go:148-151`) over 3 items → "tapestry, jacquard and darn" / "tapestry, jacquard or darn". `finishedRun` (`shed.go:164`) admits a jacquard run record. Correct.

**Findings:** none.

**Tool calls:**
1. Read `loomrecipe.HasEngine` and the tokencount `countedRecipes` and `recipeList` call sites. The manifest lacked whether `HasEngine` reads expanded block rows, and the call sites of `recipeList` and `countedRecipes`.
