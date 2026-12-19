# Card 24 — loomengine-config-tables

**Create:**
- `plan:internal/loomengine#TestResolveModelsAndTimeouts` -> `func TestResolveModelsAndTimeouts(t *testing.T)`

**Delete:**
- `internal/loomengine/arras_test.go`
- `internal/loomengine/driver_test.go`
- `internal/loomengine#TestLoadMotifConfig`
- `internal/loomengine#TestLoadConfig_NotInitialized`
- `internal/loomengine#TestResolveReview`
- `internal/loomengine#TestResolveReview_Assist`
- `internal/loomengine#TestCapAssistTimeout`
- `internal/loomengine#TestCapParentReviewWait`
- `internal/loomengine#TestCapParentJudgeWait`
- `internal/loomengine#TestResolveJudge`
- `internal/loomengine#TestResolveReviewAndJudge_MalformedSpec`

**Edit:**
- `internal/loomengine#TestLoadConfig_Loads`
- `internal/loomengine#TestLoadConfig_Refuses`
- `internal/loomengine#TestLoadConfig_WarnsOfADiscussionBlockInLoom`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**After:**
- `23-loomengine-rig`

**Intent:** Give `internal/loomengine` one table each for config load, refusal and warning, and one for model and timeout resolution (D4), and drop the rows that re-check `configengine`'s layering and tag rules (D5).

Config:
- `TestLoadConfig_Loads` takes the load rows of `TestLoadMotifConfig` and of `arras_test.go`'s `TestLoadTapestryConfig`, its plan-perch loads and timeout accessors included, each row naming the loader it calls.
  It drops its "hub stack" table and the rows that assert only `configengine`'s layering: a local value winning, a worktree list replacing the default whole, and a retired key ignored in a layer, wherever they sit.
  The move-table checks stay one row per loader, since the move table is `loomengine`'s own (`movedkeys.go`).
- `TestLoadConfig_Refuses` takes the refusal rows of the two deleted tests and `TestLoadConfig_NotInitialized`'s unanchored and subpath-anchored rows with their recovery hint.
  It drops the rows that assert only `configengine`'s rules: a local guarded key, a shed key in a local file, a hub base mapping where a model-spec belongs.
  It keeps the old-key-name rows judged by the move table, and the hard-cap-below-soft-cap row, which is loomengine's rule; that row asserts the refusal names both keys, not the layer route `configengine` words.
- `TestLoadConfig_WarnsOfADiscussionBlockInLoom` becomes the warning table, its one row the discussion block in `loom.yaml` naming `loom.discussion.max_bounces` and `lym config reconcile --apply`; it stays unparallel, since it captures the process log.
- `TestConfigTemplate_ContainsEveryConfigYAMLTag`, which a `//lym:seam` marker carries, stays as it is: it checks loomengine's own structs against its own templates.

Models and timeouts: `TestResolveModelsAndTimeouts`, in `review_test.go`, is one table whose rows name the resolver they call and its config rows, and assert the resolved model, timeout or refusal from literals.
It takes the rows of `driver_test.go`'s three tests (`TestResolveDriver`, `TestResolveDriver_Refuses`, `TestResolveDriver_EmptyDriverIsOffDefault`) and of `TestResolveReview`, `TestResolveReview_Assist`, `TestCapAssistTimeout`, `TestCapParentReviewWait`, `TestCapParentJudgeWait`, `TestResolveJudge` and `TestResolveReviewAndJudge_MalformedSpec`.
`TestLoomReviewsDir` stays.
`arras_test.go` and `driver_test.go` are deleted whole: their tests are the rows above, and the rig already moved their helpers.

Each deleted test and dropped row gets its ledger line in the `loomengine` section, naming its row, or `configengine`'s own answer.
Estimate: 0 seconds added to one `tier0` run; the rows run the loads and resolutions of the tests they replace, less the dropped ones.

**ImpactSummary:** Thirteen loomengine config and resolver tests fold into four tables and two test files go; production code and other packages are untouched.
