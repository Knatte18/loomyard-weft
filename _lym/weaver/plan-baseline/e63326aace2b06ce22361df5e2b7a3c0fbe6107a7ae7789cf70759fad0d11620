# Card 25 — loomengine-seat-arbiter-tables

**Create:**
- `plan:internal/loomengine#TestSeatTables` -> `func TestSeatTables(t *testing.T)`
- `plan:internal/loomengine#TestArbiterRecords` -> `func TestArbiterRecords(t *testing.T)`

**Delete:**
- `internal/loomengine/discussiontable_test.go`
- `internal/loomengine/raddletable_test.go`
- `internal/loomengine/parts_test.go`
- `internal/loomengine/partsplan_test.go`
- `internal/loomengine#TestPlanTable`
- `internal/loomengine#TestIsArbiterStrand`
- `internal/loomengine#TestSettlementEventDraft`
- `internal/loomengine#TestSettleEventDraft`
- `internal/loomengine#TestArbiterAttempts`
- `internal/loomengine#TestReadArbiterVerdict`
- `internal/loomengine#TestArbiterAppliedAndMarkerRemoval`
- `internal/loomengine#TestArbiterPaths`

**Edit:**
- `cmd/lym#pathRules`
- `internal/loomengine#TestProducerSpecs_SkillsAndParentDirective`
- `docs/research/no-fake-other-modules/loom-landing.md`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Uses:**
- `internal/loomengine#TestArbiterJSONRecords`

**After:**
- `23-loomengine-rig`

**Intent:** Give `internal/loomengine` one table of seat tables over config rows and one of arbiter records beside the kept round-trip flow (D4), and drop the seat tables' assertions of `planparser`'s and `partsparser`'s path values (D5).

`TestSeatTables`, in `plan_test.go`, is one table whose rows name the seat table they build, discussion, raddle, parts, parts-plan or plan, with its config rows, and assert the seats Go builds: their models, timeouts, lens forks, the fragment chosen by engine or depth, and the values Go fills into the prompts.
It takes the rows of `TestDiscussionTable`, `TestDiscussionTable_Refuses`, `TestRaddleTable`, `TestRaddleModeAt`, `TestPartsTable`, `TestPartsPlanTable` and `TestPlanTable`, refusals included.
An assertion that a path equals a `planparser` or `partsparser` value, such as `planparser.PlanDir` or `partsparser.PartOverview`, is dropped; the row asserts the seat reads the path the table was given.
The subpath-anchored `PlanTable` case and the worktree-root case both stay rows, since the comments above `cmd/lym/pathrules_test.go`'s `pathRules` name them; both comments name `TestSeatTables` in place of `TestPlanTable` (D8).
`TestProducerSpecs_SkillsAndParentDirective`'s `//testtiming:keep` reason, which names `TestDiscussionTable` and `TestPlanTable`, names `TestSeatTables` (D8).
`requireCodexForkWording` stays as a check of which fragment Go chose by engine.
The helpers of the four deleted files that the table uses, the discussion and parts layouts, `writePartsFile` and `partsPlanHooks`, move into `plan_test.go`; one nothing reads goes.
The four `Config` literal builders, `discussionTableConfig`, `planTableConfig`, `partsTableConfig` and `partsPlanConfig`, fold into one builder in `plan_test.go` that each row calls with its own values (D3).
The four files are deleted whole, each holding only tests that become rows and those helpers:
`discussiontable_test.go` (`TestDiscussionTable`, `TestDiscussionTable_Refuses`), `raddletable_test.go` (`TestRaddleTable`, `TestRaddleModeAt`), `parts_test.go` (`TestPartsTable`) and `partsplan_test.go` (`TestPartsPlanTable`).
`docs/research/no-fake-other-modules/loom-landing.md`'s `## loomengine` rows naming those files, and `partsPlanHooks` in `partsplan_test.go`, name `plan_test.go`, their verdicts kept (D8).

`TestArbiterRecords`, in `arbiter_test.go`, takes the rows of `TestIsArbiterStrand`, `TestSettlementEventDraft`, `TestSettleEventDraft`, `TestArbiterAttempts`, `TestReadArbiterVerdict`, `TestArbiterAppliedAndMarkerRemoval` and `TestArbiterPaths`, each row naming the function it calls and its expected record or value from literals.
`TestArbiterJSONRecords` stays the record round-trip flow.

Each deleted test and dropped assertion gets its ledger line in the `loomengine` section.
Estimate: 0 seconds added to one `tier0` run.

**ImpactSummary:** Fourteen loomengine tests and four test files fold into two tables; production code is untouched, and one cmd/lym guard comment and one inventory section follow the renamed homes.
