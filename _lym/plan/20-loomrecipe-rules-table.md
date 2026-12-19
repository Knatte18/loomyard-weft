# Card 20 — loomrecipe-rules-table

**Create:**
- `plan:internal/loomrecipe#TestShippedRecipeRules` -> `func TestShippedRecipeRules(t *testing.T)`

**Delete:**
- `internal/loomrecipe/fansettings_test.go`
- `internal/loomrecipe/languageskills_test.go`
- `internal/loomrecipe/decisionswitches_test.go`
- `internal/loomrecipe/gatequiescence_test.go`
- `internal/loomrecipe#TestRecipe_StructuralCheckHasNoFindings`
- `internal/loomrecipe#TestRecipe_FinalizeDeclaresNoReroute`
- `internal/loomrecipe#TestRecipe_PRReviewDeclaresNoReroute`
- `internal/loomrecipe#TestRecipe_WebsterReroutesToPlanReview`
- `internal/loomrecipe#TestShippedRecipe_ClusterExcludesAgreesWithPartnerFan`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Uses:**
- `internal/loomrecipe#testEnv`

**After:**
- `18-loomrecipe-rig`

**Intent:** Fold the shipped-recipe consistency rules into one table, `TestShippedRecipeRules`, in `recipe_test.go` (D4).
Each row names one rule and a function over the embedded shipped recipes that returns the rows breaking it; the row asserts that the list is empty for every shipped recipe.

The rules and the tests they come from:
- every embedded recipe parses with no structural finding (`TestRecipe_StructuralCheckHasNoFindings`);
- Finalize and PR-Review declare no reroute, and Webster reroutes to Plan-Review (`TestRecipe_FinalizeDeclaresNoReroute`, `TestRecipe_PRReviewDeclaresNoReroute`, `TestRecipe_WebsterReroutesToPlanReview`);
- a row's cluster excludes agree with its partner's fan (`TestShippedRecipe_ClusterExcludesAgreesWithPartnerFan`);
- fan settings agree within a segment (`fansettings_test.go`: `TestShippedRecipes_FanSettingsAgreeWithinSegment`);
- code rounds carry the language skills (`languageskills_test.go`: `TestShippedRecipes_LanguageSkillsOnCodeRounds`);
- the rows that ask the parent set the decision switches (`decisionswitches_test.go`: `TestDecisionSwitches_SetOnTheRowsThatAskTheParent`);
- no gated row authorizes fork subagents, and the Webster round carries no gate key (`gatequiescence_test.go`: `TestNoGatedRowAuthorizesForkSubagents`, `TestWebsterRoundCarriesNoGateKey`); the file's two `//testtiming:keep` reasons move onto the table's marker when its rows still need one.
`TestClusterExcludesMismatches_Cases`, the self-test of the cluster-exclude rule over mutated recipes, stays in `clusterexcludes_test.go`, and so does any helper of a deleted file the table's rules call, moving into `recipe_test.go`.
The kept guards are no part of this card: `seam_enforcement_test.go`, `overlay_seam_guard_test.go`, and `coverage_guard_test.go`, which `internal/shedrecipe/entries_simple.go` names.
`approveseam_test.go` and `interruptpolicy_meta_test.go` stay as they are, since `internal/loomcli/parity_test.go` and `internal/loomshed/interruptpolicy_test.go` name them.

Each deleted test gets its ledger line in the `loomrecipe` section, naming its rule's row.
Estimate: 0 seconds added to one `tier0` run, since each rule reads the recipes the deleted tests read.

**ImpactSummary:** Ten loomrecipe tests and four test files fold into one rules table; production code and other packages are untouched, and the files other packages name stay.
