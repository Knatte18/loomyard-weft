# Card 18 — loomrecipe-rig

**Move:**
- `internal/loomrecipe#testEnv`
- `internal/loomrecipe#wantProducerTable`
- `internal/loomrecipe#wantProducerRow`
- `internal/loomrecipe#rowEngines`
- `internal/loomrecipe#bouncerType`
- `internal/loomrecipe#burlerReviewType`
- `internal/loomrecipe#burlerFixType`
- `internal/loomrecipe#driftBaselineType`
- `internal/loomrecipe#driftAwaitType`
- `internal/loomrecipe#driftExpectType`
- `internal/loomrecipe#driftVerifyType`
- `internal/loomrecipe#producerDef`
- `internal/loomrecipe#setCodeBudget`
- `internal/loomrecipe#setBudgets`
- `internal/loomrecipe#budgetsOf`
- `internal/loomrecipe#motifRowNames`
- `internal/loomrecipe#wantPawlRows`
- `internal/loomrecipe#wantDarnProducerTable`
- `internal/loomrecipe#hardenRing`
- `internal/loomrecipe#loomReviewSegments`

**Intent:** Make `internal/loomrecipe/fixture_test.go` the one rig, holding the shape helpers the shipped-recipe tests share (D3).
Every member listed moves, unchanged, to `internal/loomrecipe/fixture_test.go`, from `shape_test.go`, `drift_test.go`, `darnrecipe_test.go`, `reviewbudget_test.go`, `blockrecipes_test.go`, `pawlrecipe_test.go` and `hardenerrecipe_test.go`.
They are the members two or more test files use, and the per-recipe expectations the variant table reads.
`blockProducerType`, `dependencyAwaitType` and `wantSequenceOrder` stay where they are, each used by one file.
A grouped `var` block moves only the members listed; a block left empty goes.
No caller changes, since every member stays in package `loomrecipe`, and no test changes what it asserts.
The rig's existing helpers, the real-shed fixture, stay as they are; no new kind of stand-in appears.
Estimate: 0 seconds added to one `tier0` run.
