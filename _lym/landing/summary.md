# Admit jacquard beside tapestry and cost discussed tapestry as jacquard

A jacquard run plans, builds and lands from a decision record stored before it starts.
Its rows are the same ones a tapestry run walks after Discussion.
Several closed recipe lists named tapestry for those shared paths but not jacquard.
This change adds jacquard to each of them.
It also moves a discussed tapestry run's cost into the jacquard cost cell, because that run walked jacquard's rows.

## Changes

- **Batten** (`internal/battencli/wire.go`): `childRecipeSupported` admits jacquard as a child recipe.
  `unsupportedChildRecipeRefusal` names jacquard among the recipes that have a bootstrap verb,
  and lists it as a valid Board task type.
- **Arbiter description** (`internal/loomcli/arbiterprompt.go`): a recipe with a `PlanWrite` row and no `DiscussionWrite` row is now described as
  "a task driven from its stored decision record to landing" instead of "from discussion to landing".
  Tapestry's description is unchanged, because its expanded rows still hold Discussion.
- **Report run selection** (`internal/reportengine/runs.go`): `runRecipes` includes jacquard.
  The report therefore selects finished jacquard runs as full runs and gives each recipe its own phase medians.
  A jacquard run with a Finalize row is no longer read through the done-status test in the cost report.
- **Phase tables** (`internal/reportengine/timingspans.go`): jacquard's table is tapestry's without the Discussion and Motif families.
  Both tables map the `Jacquard` block row and `Record-Seed` to the setup phase, which is Preflight's phase.
  A tapestry run's `Jacquard` and `Record-Seed` rows used to count under the other phase and add a finding.
- **Cost cells** (`internal/reportengine/cost.go`): `costCellRecipe` puts a tapestry run whose `stored_record` is true under jacquard.
  The profile and the flag stay, so the tapestry cell with `stored_record` true stays empty.
  Only the cost-cell key changes: run reports and phase tables keep the recipe the run's seed names.
- **tokencount** (`tools/tokencount/shed.go`): the default selection also counts finished jacquard runs.

## Design decisions

- Fallbacks that read tapestry when a run has no seed, an empty recipe name or an unknown recipe stay tapestry.
  These are `resolveSeedRecipe`, `recipeLabel`, `peerRecipe`, `recipeHoldsPlanReview`, `recipeHasEngine` and `recipeIsLoom`.
  Record-Seed's re-seed reader in `recordSeedDeps` also stays tapestry, because that path re-runs a task as tapestry by design.
- Raddle's part recipe list (`internal/loomcli/raddlecontext.go` and `internal/raddleparser`) still names only tapestry and darn.
  Changing which recipe raddle files a part under is separate work.
- Two cases are counted under jacquard even though they ran Discussion, and the cost cell accepts both because they are rare.
  One is a tapestry run of an entry that was flagged discussed but whose record file was missing.
  The other is a jacquard run re-seeded as tapestry after Record-Seed's stop, which keeps its first seed's usage record.

## Tests

- `TestChildRecipeSupported` admits jacquard and checks that the refusal names it.
- `TestRecipeKeyedWiring` adds a jacquard row: plan verify source, plan directory, the stored-record description and no Sketch finish.
- `TestCompute_SelectsRuns` selects a finalized jacquard run as a full run carrying its recipe.
- `TestComputeTiming` times a jacquard run and a tapestry run that pass through `Jacquard` and `Record-Seed`.
  Both rows count under setup with no finding, and the jacquard medians hold no discussion phase.
- `TestComputeCost` checks that a tapestry run with `stored_record` true lands in the jacquard cell,
  and one with false stays in tapestry's.
- tokencount's `recipeList` test reads "tapestry, jacquard and darn".

## Merge danger

**Door:** two-way
**Blast radius:** report
