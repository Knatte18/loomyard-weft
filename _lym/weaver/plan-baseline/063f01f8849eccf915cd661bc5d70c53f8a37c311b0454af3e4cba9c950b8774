# Card 30 — burlerengine-prompt-table

**Create:**
- `plan:internal/burlerengine#TestComposePrompt_FillsAndFragments` -> `func TestComposePrompt_FillsAndFragments(t *testing.T)`

**Delete:**
- `internal/burlerengine/parentseat_test.go`
- `internal/burlerengine#TestFixWork_Rerun`
- `internal/burlerengine#TestComposePrompt_FocusDirective`
- `internal/burlerengine#TestComposeFixPrompt_TargetInstructions`
- `internal/burlerengine#TestComposePrompt_MinimalProfile`
- `internal/burlerengine#TestComposePrompt_ParentDirective`
- `internal/burlerengine#TestComposePrompt_FixScope`
- `internal/burlerengine#TestComposeFixPrompt_Conditions`
- `internal/burlerengine#TestComposePrompt_ToolUse`
- `internal/burlerengine#TestComposePrompt_PriorRounds`
- `internal/burlerengine#TestComposePrompt_ClusterRules`
- `internal/burlerengine#TestComposePrompt_FrictionDirective`
- `internal/burlerengine#TestTemplate_FillsWithAllMarkers`
- `internal/burlerengine#TestTemplate_OptionalDirectives`
- `internal/burlerengine#TestComposePrompt_ReadsEditedStencilFromDisk`
- `internal/burlerengine#TestComposePrompt_RendersEngineBlocksForTheHalfsEngine`
- `internal/burlerengine#TestEngine_HalvesRenderEngineBlocksForTheirOwnEngine`
- `internal/burlerengine#TestComposeReviewPrompt_AssistRules`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**After:**
- `27-burlerengine-rig`

**Intent:** Fold `internal/burlerengine`'s prompt tests into one table, `TestComposePrompt_FillsAndFragments`, in `prompt_test.go`, whose rows assert the values Go fills and the fragments Go chooses, with no row per marker (D4, D5).

Each row names a profile and options, composes the review or fix prompt, or the half's seat prompt, and asserts what Go put there: the value it filled, or which fragment it chose and the other's absence.
The rows, each from the tests it replaces:
- the rerun statement and archived report path (`TestFixWork_Rerun`); the focus text reaching the explore step (`TestComposePrompt_FocusDirective`); the target instructions (`TestComposeFixPrompt_TargetInstructions`);
- the parent and no-parent variants (`TestComposePrompt_ParentDirective`), and the parent rules block (`parentseat_test.go`'s `TestParentRulesBlock`);
- the fix scope, tool use and friction variants (`TestComposePrompt_FixScope`, `TestComposePrompt_ToolUse`, `TestComposePrompt_FrictionDirective`); the `--guards` and routed design findings (`TestComposeFixPrompt_Conditions`);
- the prior rounds (`TestComposePrompt_PriorRounds`); the cluster lens bullets in fan order and their byte equality with the solo render (`TestComposePrompt_ClusterRules`); the assist rules (`TestComposeReviewPrompt_AssistRules`);
- the engine block each half renders for its own engine (`TestComposePrompt_RendersEngineBlocksForTheHalfsEngine`, `TestEngine_HalvesRenderEngineBlocksForTheirOwnEngine`); an on-disk edit of a stencil reaching the prompt (`TestComposePrompt_ReadsEditedStencilFromDisk`);
- the minimal profile's instruction paths and that no seat stencil carries the cluster block (`TestComposePrompt_MinimalProfile`), with its checks of the stencils' static pointers dropped as wording pins;
- one row that a missing marker value is an error naming the marker, and one that an optional marker renders empty in place, from `TestTemplate_FillsWithAllMarkers` and `TestTemplate_OptionalDirectives`, whose per-marker cases go as marker pins.
Their `//testtiming:keep` markers at `template_test.go:105`, `:200` and `:283` and `prompt_test.go:297` go with them, or their reasons move onto the table's marker when a row still needs one; the two that name `TestAnswerParentAsk` go with their tests.
`TestWarnIfFocusMarkerAbsent` stays for the deletion card.
`parentseat_test.go` is deleted whole: it holds one test, `TestParentRulesBlock`, which becomes a row, and its header names only `parentreview_test.go`.
`template_test.go`'s marker-value helpers stay where a row uses them and go otherwise; the file goes when it is left empty.

Each deleted test and dropped wording check gets its ledger line in the `burlerengine` section, naming its row, or naming it a wording or marker pin.
Estimate: 0 seconds added to one `tier0` run, since the rows compose the prompts the tests composed.

**ImpactSummary:** Eighteen burlerengine prompt tests and one test file fold into one table; production code and other packages are untouched.
