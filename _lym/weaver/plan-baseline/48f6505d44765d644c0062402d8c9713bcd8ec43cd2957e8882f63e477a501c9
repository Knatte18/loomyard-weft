# Card 21 — pairteardown-cut

**Create:**
- `plan:internal/pairteardown_test#builderCallCap` -> `const builderCallCap = 0`
- `plan:internal/pairteardown_test#TestPairteardownTests_StayWithinTheBuilderCallCap` -> `func TestPairteardownTests_StayWithinTheBuilderCallCap(t *testing.T)`

**Edit:**
- `internal/pairteardown#`
- `docs/research/no-fake-other-modules/loom-landing.md`
- `pattern/PATTERN-run-fsm.md`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**Uses:**
- `internal/testkit/scankit#RequireFixtureBuilderCap`

**After:**
- `15-pairteardown-rules`
- `16-pairteardown-rig-flow`
- `19-redundancy-reports`
- `20-landingshed-cut`

**Intent:**
Cut `internal/pairteardown`'s narrow tests (D1, D4, D7) by the saved report `.scratch/test-redundancy-test-cut-landing-fabric-pairteardown.md`.
This card touches the package's `_test.go` files, its `doc.go`, the comments step 6 names, `pattern/PATTERN-run-fsm.md`, and production code only by deleting what nothing calls after the cut.

1. Delete a test when a row of `TestTeardownRules` (card 15), a kept pure function's table or the flow of card 16 holds its rule, when it re-checks a lower package's rule, when it pins wording, or when it pins a past finding a row or flow covers (D7).
   The existing tier1 tests `TestRemoveOrphanPair`, `TestRemovalsOfAReviewPair`, `TestRemoveBenchPairs`, `TestHandOverOwnedElsewhere`, `TestPushRun_*`, `TestReadRunPulled` and `TestReadRun_ListingAndCache` go where `TestTeardown_EndedPairFlow` holds their steps.
2. Delete `runFakes`, `removeRecorder` and `recordingRemover` with their tests, `TestReadRun`, `TestReadRun_RowNamesMatchTheBattenRecipe`'s fake use, `TestTeardown_OriginSeams` and `TestRemoveThrough_HandsTheRequestToTheOriginRemoval`, once their rules are rows or flow steps (D4).
   `TestReadRun_RowNamesMatchTheBattenRecipe` stays when it pins the run read's row names against the batten recipe, which no row holds, moved off `runFakes`.
3. Delete every `fakeSubstrates` test bar `TestTeardown_CallSequence` and `TestEndForCancel`, which keep it for the pull-request close's place in the call order (D4);
   `TestCloseOpenPullRequest` stays over `closeRecordingAPI`. `fakeSubstrates` keeps only what those two tests build on.
4. Keep `teardown_enforcement_test.go`'s guards (D7) and the tier2 `teardown_integration_test.go` (D6). Delete every hub builder outside `broadrig_test.go` bar the tier2 test's, and every helper or export nothing uses after the cut (D5).
5. `builderbudget_test.go` (tier0, package `pairteardown_test`, `!windows` like the package's other external files):
   `TestPairteardownTests_StayWithinTheBuilderCallCap` calls `scankit.RequireFixtureBuilderCap` over `internal/pairteardown` with `builderCallCap` at the post-cut count (the `0` is a placeholder), advising a `TestTeardownRules` row or a flow step. It adds under 0.3 seconds to one tier0 run.
6. `internal/pairteardown/doc.go` gains a paragraph on the rig, the flow, the rule rows and the kept fakes, naming no deleted fake; `teardown.go`'s comment on `Teardown`'s function fields no longer says the untagged tests drive the sequence with fakes.
   The comment at `internal/pairteardown/followup.go:21` names the test that keeps the `runShedRow` pin: `TestReadRun_RowNamesMatchTheBattenRecipe` when step 2 keeps it, else the `TestTeardownRules` row that replaces it.
   In `pattern/PATTERN-run-fsm.md`, the holders `TestReadRun` and `TestPushRun_HandsOverOnATakeover` become the `TestTeardownRules` row or `TestTeardown_EndedPairFlow` step that replaces each.
7. In `docs/research/no-fake-other-modules/loom-landing.md`'s `pairteardown` section (D11): `runFakes`, `removeRecorder` and `recordingRemover` say done and name what replaced them;
   `fakeSubstrates` says it is removed elsewhere and kept only for `TestTeardown_CallSequence` and `TestEndForCancel`; `closeRecordingAPI` stays, naming `TestCloseOpenPullRequest`.
8. Add a `### pairteardown` part to the figures file's `## Deleted tests`, naming for each deleted test file the row or flow step now holding each rule (D7).

**ImpactSummary:** Test-only across internal/pairteardown's test files and doc.go, plus its inventory rows and the test names in one pattern entry; production changes only by deleting code nothing calls after the cut.

**Commit:** 21: Cut pairteardown's narrow tests to the rule rows and the ended-pair flow
