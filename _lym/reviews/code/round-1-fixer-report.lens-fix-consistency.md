```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set (the raddle spec, the tokencount comments, `docs/overview.md` and the landing summary's blast radius).

No findings.

- **Raddle spec:** the new `cells` sentence, the example's `cell_line` and `cells` values agree with `costCellRecipe`, with `internal/reportengine/doc.go:165-166` and with the filing code, which sets `Discussed = true`. The `cost.line` and `next_best.line` text still reads correctly, since it names the part's recipe. The raddle stencil defers the format to the spec and names no cell recipe.
- **tokencount:** the two wrappers and the test comment agree with `countedRecipes` and `tools/tokencount/main.go:26`.
- **Overview:** the recipe list matches `runRecipes`, `internal/reportengine/runs.go:2` and `doc.go:30`.
- **Blast radius:** it agrees with the summary's `## Changes` list.
- **Outside the change set:** `internal/loomcli/arm.go:431` still says "tapestry and darn runs" about halt routing. The fix neither touched nor reached it.

Tool calls:
1. Grepped code, contracts, tools and docs for other statements of which recipes' runs are counted, because my context had searched only some directories.
2. Read the raddle stencil's cost and cell lines and the cost section of the `reportengine` doc, because my context held only isolated grep hits from them.
