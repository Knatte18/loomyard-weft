# Card 19 — loomrecipe-variants-table

**Create:**
- `plan:internal/loomrecipe#TestRecipeVariants` -> `func TestRecipeVariants(t *testing.T)`

**Delete:**
- `internal/loomrecipe/hardenerrecipe_test.go`
- `internal/loomrecipe/raddlerecipe_test.go`
- `internal/loomrecipe/samplerrecipe_test.go`
- `internal/loomrecipe/blockrecipes_test.go`
- `internal/loomrecipe#TestNewDarn_RowsMatchTheDarnTable`
- `internal/loomrecipe#TestPawlRecipe`
- `internal/loomrecipe#TestRowNames_FollowEachRecipesRowOrder`

**Edit:**
- `docs/research/no-fake-other-modules/loom-landing.md`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Uses:**
- `internal/loomrecipe#testEnv`
- `internal/loomrecipe#wantProducerTable`
- `internal/loomrecipe#wantDarnProducerTable`
- `internal/loomrecipe#wantPawlRows`
- `internal/loomrecipe#hardenRing`
- `internal/loomrecipe#motifRowNames`

**After:**
- `18-loomrecipe-rig`

**Intent:** Fold the per-recipe shape tests into one table over the recipe variants, `TestRecipeVariants`, in `recipe_test.go` (D4).
One row per variant, tapestry, darn, hardener, pawl, raddle, sampler and the motif and arras blocks, builds the recipe with `New` over `testEnv` and asserts the variant's row order, its rings (each row's `on_done` and `on_stuck` targets the recipe declares) and its profile settings, against the literal expectations the rig holds.
The block rows read `testdata/tapestry-rows-before-motif.yaml` as `TestTapestryBlocks` does,
and `withCurrentSettingNames` and `renameSettingRefs`, which that read needs, move from `blockrecipes_test.go` into `recipe_test.go` with them.

The deleted tests and where each goes:
- `TestNewDarn_RowsMatchTheDarnTable` and `TestPawlRecipe`, its New and Routing halves: the darn and pawl rows.
- `TestRowNames_FollowEachRecipesRowOrder`: the row-order column of every row.
- `hardenerrecipe_test.go`: `TestHardenerRecipe`, its on-done route, on-stuck ring and profiles, the hardener row; its `//testtiming:keep` reason at line 26 moves onto the table when the row still needs it.
- `raddlerecipe_test.go`: `TestRaddleRecipe`, the raddle row.
- `samplerrecipe_test.go`: `TestSamplerRecipe`, the sampler row; its engine-row cases are the row's rings, its perch and landing option sets one row each.
- `blockrecipes_test.go`: `TestTapestryBlocks`, `TestMotifRecipeRunsAlone` and `TestArrasRecipeRunsAlone`, the block rows.
`darnrecipe_test.go`'s other tests, `pawlrecipe_test.go`'s two hold tests and `plansplit_test.go` stay for the deletion card.
`docs/research/no-fake-other-modules/loom-landing.md`'s `## loomrecipe` row naming `blockrecipes_test.go` with its testdata file names `recipe_test.go`, its verdict kept (D8).

Each deleted test gets its ledger line in the `loomrecipe` section, naming its row.
Estimate: 0 seconds added to one `tier0` run; the rows build the recipes the deleted tests built.

**ImpactSummary:** Nine loomrecipe tier0 tests and four test files fold into one table; production code is untouched and one inventory row follows the moved fixture.
