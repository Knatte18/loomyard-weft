## Batch 01-loomcli-rig, attempt 1

Cards 1-6 are done and the batch gate passed. internal/loomcli went from 39891 test lines and 322 top-level tests to 36722 and 256.
The before figures and one line per removed test are in .scratch/test-cut-loom-plan-ledger.md, whose other package sections are still empty.
Shared receivers, fakes and writers of loomcli's tests are in internal/loomcli/receivers_helper_test.go; newDriverReceiver is the one driver and resume builder.
The gate's comment lint refuses a sentence wrapped over two comment lines and a comment line of 120 characters or more; write one sentence per line.
For bulk call-site renames, gofmt -r with a rewrite rule over the package's test files works, followed by goimports -w.
Dropped assertions are recorded as Loosened-Check trailers in the card commits.
A stale test name, TestDriftDeps_RunWhereTheStepsDirResolves, sits in a keep reason in internal/loomcli/driftwiring_test.go and predates this batch.

Reads:
- `internal/loomcli/receivers_helper_test.go`: the shared receivers, fakes, status and config writers of loomcli's tests
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines
- `internal/loomcli/notifystamp_integration_test.go`: the pair-hub notice family flow and startNoticeOrch

## Batch 07-loomcli-badreed-steps, attempt 2

Cards 7, 8, 9, 23, 27 and 28 are committed and the batch gate passed.
loomcli's builderCallCap is now 222 (222 counted sites); card 33 recounts it after later parent merges.
burlerengine's test-count baseline is raised for TestConcludeHalf (141 against 139 at the merge base).
Card 29 removes the Review and Fix outcome tables whose rows that table holds, which brings the count back down.
burlerengine's fakes and fixtures are in rig_helper_test.go: newTestProfile(t, profileOptions{...}) and testFanConfig(standard...).
concludeHalf is in conclude.go; factsOfRun is the errors.Is mapping the engine flow of card 29 must keep reached.
loomengine writes module config with seedModuleConfig; layouts come from planTableLayout(t, anchorRel).
A gate run can end in a cold fixer that commits its own `fix:` commit; read git log after a gate.
Once, such a commit dropped a file name a card required in a header, to shorten an over-long comment line.
.scratch/test-cut-loom-plan-ledger.md holds loomcli's removed-test lines; its other package sections are still empty.

Reads:
- `internal/burlerengine/rig_helper_test.go`: the fake shuttle, review texts, profile and fan-config builders and stencil seeders
- `internal/burlerengine/conclude.go`: conclusionFacts, factsOfRun and concludeHalf
- `internal/burlerengine/review_test.go`: the review table-shape, outcome, digest and probe/resume tables
- `internal/burlerengine/fix_test.go`: the fix table-shape, outcome, refusal and probe/resume tables
- `internal/loomengine/config_test.go` lines 25-95: seedModuleConfig, seedLoomConfig, writeLensesYAML and seedConfigsWith
- `internal/loomengine/plan_test.go` lines 25-50: planTableLayout and planTableConfig
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines

## Batch 10-planglyph-rig, attempt 1

Cards 10 and 11 are committed and the batch gate passed.
planglyph's one fixture copier is copyChainFixture(t, name) in glyphchain_helper_test.go; newGlyphChainRepo moves the initialised .git into that copy.
planglyph's test-count baseline is raised for TestGitQueryError (217 against 215 at the merge base); name that test and its area, the git-query error precedence, in the change description.
Cards 12 and 13 cut planglyph tests, which should bring the count back down.

Reads:
- `internal/planglyph/glyphchain_helper_test.go`: shape table, fixture copiers, plan and card builders, gate assertions
- `internal/planglyph/glyphchain_integration_test.go` lines 28-45: newGlyphChainRepo, the real-git rig over the Go fixture
- `internal/planglyph/delta_integration_test.go` lines 28-55: newDeltaFixtureRepo and its git helper
- `internal/planglyph/repo_test.go`: query wrapper tests, TestGitQueryError and TestEnsureResolveCoverage
- `internal/planglyph/gitquery.go`: gitQueryFacts and gitQueryError

## Batch 12-planglyph-two-flows, attempt 1

Cards 12-14 are committed and the batch gate passed.
planglyph's tier1 tests are now TestGlyphChain_OverOneRealRepository and TestHostileGit_RunsNoPlantedCodeAndIsNoQuarryOutage, both over newGlyphChainRepo.
writePlanFixture and writeFixtureFiles are gone: use writeLanguagePlan(t, "go", cards) and applyEdits(t, root, wholeFiles(files)).
TestBindHandles_OtherPackageMatchStillCountsTowardMismatch is now TestBindHandles_CountMismatchRewritesNothing.
planparser has goodPlanVariant(t, files) in parse_test.go; an empty value removes the file.
gofmt -r with a rewrite rule also turns contiguous map[int]string card literals into slices.
The card gate's cold fixer rewraps comment lines and leaves those edits uncommitted, so read git status before the card commit.
The ledger's planglyph section is filled.

Reads:
- `internal/planglyph/glyphchain_helper_test.go`: shape table, codeEdit, applyEdits, wholeFiles, plan and card builders, gate assertions
- `internal/planglyph/glyphchain_integration_test.go` lines 28-75: newGlyphChainRepo, startLeg and the real-git flow's leg list
- `internal/planparser/parse_test.go` lines 21-60: writePlanFiles, minimalOverview and minimalCardFile
- `internal/planparser/parse_test.go` lines 793-830: goodPlanDir and goodPlanVariant
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines

## Batch 15-planparser-findings-table, attempt 1

validate_test.go went from 2835 to 994 lines, so card 16 and card 17 start with the planparser line budget of card 15 already met.
TestValidate_Findings is split into row functions by check family; a new Validate case is a findingRow in one of them.
A row replaces golden card files or overview strings; goldenCard, group, editCard, renameBody, arrow and indexedPlan in validate_test.go build them.
The golden plan's Go glyphs are malformed under language csharp, so a csharp glyph-malformed row keeps one card.
validCard, cardOfType, countFor and materializeFiles stay for other planparser test files.
The ledger's planparser section holds card 15's lines.

Reads:
- `internal/planparser/validate_test.go` lines 180-290: findingRow, planFile and the plan-variant builders
- `internal/planparser/parse_test.go` lines 793-825: goodPlanDir and goodPlanVariant
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines

## Batch 16-planparser-rewrites-table, attempt 1

Cards 16 and 17 are committed and the batch gate passed; planparser's work in this plan is done and the ledger's planparser section is filled.
Every planparser write path (insert, remove, restore, rewrite, approve, amend) is a row of TestPlanRewrites in renumber_test.go.
The redundancy report listed candidates whose assertions differ from their covering tests; those were kept.
A card gate was once refused because the gate farm was restarting after a release deploy; the same command passed minutes later.

Reads:
- `internal/planparser/renumber_test.go` lines 140-230: fileChange, applyChanges and the rewriteRow shape of TestPlanRewrites
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines

## Batch 18-loomrecipe-rig, attempt 1

Card 18 is committed (e67562a4b and one fix) and the batch gate passed.
loomrecipe's shared shape helpers and row tables are in fixture_test.go; the wantPawlRow type stays in pawlrecipe_test.go.
The gate farm refused this hub for a while after a release deploy (build ids differed); the parent restored it.
The ledger's loomrecipe section is still empty.

Reads:
- `internal/loomrecipe/fixture_test.go` lines 455-820: buildSequenceFixture, testEnv, producerDef, the producer row tables and the budget setters

## Batch 19-loomrecipe-variants-table, attempt 1

Card 19 is committed and the batch gate passed.
loomrecipe's per-recipe shape tests are the rows of TestRecipeVariants in recipe_test.go; a new variant case is a recipeVariant row.
chainEdges, ringEdges, mergedEdges, rowNamesOf and parsedRows are in recipe_test.go.
A card gate can start a cold fixer that edits without committing, or replies that the farm listener is draining; read git status before the card commit.
The ledger's loomrecipe section holds card 19's lines.

Reads:
- `internal/loomrecipe/recipe_test.go`: TestRecipeVariants, its variant rows and assertion helpers, and the recipe-level tests after it
- `internal/loomrecipe/fixture_test.go` lines 640-820: testEnv, producerDef, the producer row tables and the budget setters
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines

## Batch 20-loomrecipe-rules-table, attempt 1

Card 20 is committed and the batch gate passed.
The shipped-recipe consistency rules are the rows of TestShippedRecipeRules in recipe_test.go, run over every embedded recipe; a new rule is a shippedRule row.
The clusterExcludesMismatches rule and its self-test stay in clusterexcludes_test.go.
A batch gate run can end its farm vet with "the farm ran short of free space"; lym reruns that tier locally by itself.
The ledger's loomrecipe section holds card 20's lines.

Reads:
- `internal/loomrecipe/recipe_test.go`: TestRecipeVariants, TestShippedRecipeRules and its rule functions
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines

## Batch 21-loomrecipe-shed-flows, attempt 1

Cards 21 and 22 are committed and the batch gate passed; loomrecipe's work in this plan is done and the ledger's loomrecipe section is filled.
loomrecipe went from 6839 test lines and 82 top-level tests at the merge base to 5444 lines and 43 top-level tests.
The shed flows are TestSequenceFlow, TestResumeFlow and TestEscalationAndReviewBudgetFlow; carry_over and role_prefix are rows of TestShippedRecipeRules.
The result type of a shed run is shedengine.Result, not RunResult.
One card gate call failed because the farm ran another lym build than this hub; the next call of the same command ran on the farm and passed.

Reads:
- `internal/loomrecipe/sequence_test.go`: TestSequenceFlow, wantSequenceOrder, runToPRReview, assertHistory and planSplitSetting
- `internal/loomrecipe/escalation_test.go`: TestEscalationAndReviewBudgetFlow, its row functions, wireSegmentBounces and haltingProducer
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines

## Batch 24-loomengine-config-tables, attempt 1

Card 24 is committed and the card gate passed on the farm.
loomengine's config load rows are TestLoadConfig_Loads (field loader picks LoadConfig, loadMotif or loadTapestry), and its refusals are TestLoadConfig_Refuses,
whose last table holds the motif and arras cases.
Resolver and parent-wait cases are rows of TestResolveModelsAndTimeouts over one literal model registry; a new resolver case is a row there.
The ledger's loomengine section holds card 24's lines.

Reads:
- `internal/loomengine/config_test.go`: seed helpers, templateWith, loadTemplateTapestry and the load and refusal tables
- `internal/loomengine/review_test.go`: TestResolveModelsAndTimeouts and TestLoomReviewsDir
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines

## Batch 25-loomengine-seat-arbiter-tables, attempt 1

Cards 25 and 26 are committed and the batch gate passed; loomengine's work in this plan is done and the ledger's loomengine section is filled.
loomengine's test files went from 6064 lines at the merge base to 4660.
Seat tables are rows of TestSeatTables (plan_test.go, built by seatConfig); arbiter cases are rows of TestArbiterRecords.
Of the redundancy report's four candidates, TestLoadConfig_WarnsOfADiscussionBlockInLoom and TestConfigTemplate_ImplementerDefaultsToWeaverAndAcceptsALocalValue were kept, since their assertions differ.
go run ./cmd/testtiming -redundancy can fail with "wait for gate slot: context deadline exceeded" while other sessions hold both local slots; a later retry passes.
Gate runs were refused or delayed while the farm ran another lym build or was draining; the same command passed later.

Reads:
- `internal/loomengine/plan_test.go`: TestSeatTables, its seatRow shape, per-table row functions and the seat test helpers
- `internal/loomengine/arbiter_test.go` lines 20-70: arbiterRow and TestArbiterRecords
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines

## Batch 29-burlerengine-engine-flow, attempt 1

Card 29 is committed and the batch gate passed.
burlerengine's engine tests are TestEngine_ReviewFixAndResume in engine_test.go; review_test.go and fix_test.go are gone.
Card 29 removed 504 test lines net (1254 deleted, 750 added), short of the 800 the plan budgets for it:
the flow keeps the fix-work rows (skip, routed decisions, gate closure error, changed review), which TestConcludeHalf does not hold.
assist_test.go keeps assistRole, assistOpts, newAssistEngine and newAssistShuttle, which the flow uses.
The ledger's burlerengine section holds card 29's lines.

Reads:
- `internal/burlerengine/engine_test.go` lines 34-55: TestEngine_ReviewFixAndResume and the names of its row groups
- `internal/burlerengine/rig_helper_test.go`: the fake shuttle, review texts, profile and fan-config builders
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines

## Batch 30-burlerengine-prompt-table, attempt 1

burlerengine's prompt tests are TestComposePrompt_FillsAndFragments in prompt_test.go; a new prompt case is a promptRow in one of its row functions.
requireContains, requireNotContains, findLineContaining and fixStepIncludes are now in rig_helper_test.go; parentseat_test.go and template_test.go are gone.
TestWarnIfFocusMarkerAbsent stays for the deletion card and is now the only test of the focus-marker warning.
The ledger's burlerengine section holds card 30's lines.

Reads:
- `internal/burlerengine/prompt_test.go`: compose helpers, the promptRow table and its row functions, TestWarnIfFocusMarkerAbsent
- `internal/burlerengine/rig_helper_test.go`: fake shuttle, profile and fan-config builders, stencil seeders and text assertions
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines

## Batch 31-burlerengine-records-table, attempt 1

Cards 31-33 are committed and the batch gate passed; card 33's commit is empty, since builderCallCap stays 222.
The parent recorded the figures as a decision; the removed-test lists stay in .scratch/test-cut-loom-plan-ledger.md, which must be kept until the landing.
burlerengine's parent-ask and assist record moves are rows of TestParentAskAndAssistRecordMoves in parentreview_test.go.
The plan's passes do not cover tiers 2-5.

Reads:
- `internal/burlerengine/parentreview_test.go`: TestParentAskAndAssistRecordMoves, its row functions and the parent-ask helpers
- `.scratch/test-cut-loom-plan-ledger.md`: figures before and after and the removed-test lines per package
