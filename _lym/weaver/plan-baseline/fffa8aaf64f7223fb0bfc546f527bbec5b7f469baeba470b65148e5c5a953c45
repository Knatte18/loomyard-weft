# Card 7 — boardengine-verb-families

**Create:**
- `plan:internal/boardengine_test#TestUpsertVerbs` -> `func TestUpsertVerbs(t *testing.T)`
- `plan:internal/boardengine_test#TestPromoteVerbs` -> `func TestPromoteVerbs(t *testing.T)`
- `plan:internal/boardengine_test#TestPruneVerbs` -> `func TestPruneVerbs(t *testing.T)`

**Delete:**
- `internal/boardengine_test#TestUpsertTask`
- `internal/boardengine_test#TestUpsertTaskNewTaskSequentialID`
- `internal/boardengine_test#TestUpsertTaskDefaults`
- `internal/boardengine_test#TestUpsertTaskPreservesFields`
- `internal/boardengine_test#TestUpsertTaskGroupKeyError`
- `internal/boardengine_test#TestUpsertTasksBatch`
- `internal/boardengine_test#TestPromote`
- `internal/boardengine_test#TestPromoteMakesNoteATaskAndIsIdempotent`
- `internal/boardengine_test#TestPromotePreservesRecipeAndLabels`
- `internal/boardengine_test#TestPrune`
- `internal/boardengine_test#TestPruneRemovesDoneEntryAndDesignDocKeepsAbandoned`
- `internal/boardengine_test#TestPruneRemovesARaddleStoreOnceNoEntryItNamesIsLeft`

**Uses:**
- `internal/boardengine_test#newTestBoard`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** D5's tier0 broad tests, one per verb family that both the `Store` and the `Board` facade test today, over a temp-dir board, since there the facade tests repeat the store tests.
The three go in the new file `internal/boardengine/verbfamilies_test.go`.
Each is a table in package `boardengine_test`, built on `newTestBoard`; a row names the verb and whether it runs through the store or the facade, and asserts the stored and rendered result or the refusal with literal values.

- `TestUpsertVerbs` holds `TestUpsertTask` (facade) and the store's `TestUpsertTaskNewTaskSequentialID`, `TestUpsertTaskDefaults`, `TestUpsertTaskPreservesFields`, `TestUpsertTaskGroupKeyError` and `TestUpsertTasksBatch`.
- `TestPromoteVerbs` holds `TestPromote` and the facade's `TestPromoteMakesNoteATaskAndIsIdempotent` and `TestPromotePreservesRecipeAndLabels`.
  Those two carry `//testtiming:keep` directives (`internal/boardengine/board_test.go:310`, `:357`) whose reasons say they pin what no covering test asserts;
  their assertions become rows here, so the directive, with both reasons, moves onto `TestPromoteVerbs`.
- `TestPruneVerbs` holds `TestPrune` and the facade's `TestPruneRemovesDoneEntryAndDesignDocKeepsAbandoned` and `TestPruneRemovesARaddleStoreOnceNoEntryItNamesIsLeft`; the raddle-store row stays, since it guards a removed store's data.

The status and label-filter tests stay as they are: `TestSetStatus` and `TestSetRunStatus` test two verbs, and `TestListAndFindLabelFilter` and `TestFilterLabelValidation` test the store's filter results and the facade's refusal of an unconfigured label, so neither pair repeats the other.
Every assertion of a deleted test is a row or an assertion of the family test that holds it, so each deleted test's checks still hold.
The three tests replace twelve of the same tier and add about 0.3 seconds to one tier0 run at most.
Record each deleted test under its verb family in `.scratch/test-cut-figures.md`'s rule map, and write those rule-map lines into this card's commit message body.

**ImpactSummary:** Test-only: three tier0 family tables replace twelve store and facade tests in `store_test.go` and `board_test.go`; no production code changes.
