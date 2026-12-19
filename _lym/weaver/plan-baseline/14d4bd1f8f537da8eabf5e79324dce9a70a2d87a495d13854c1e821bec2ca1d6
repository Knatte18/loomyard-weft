# Card 20 — landingshed-cut

**Create:**
- `plan:internal/landingshed_test#builderCallCap` -> `const builderCallCap = 0`
- `plan:internal/landingshed_test#TestLandingshedTests_StayWithinTheBuilderCallCap` -> `func TestLandingshedTests_StayWithinTheBuilderCallCap(t *testing.T)`

**Edit:**
- `internal/landingshed#`
- `docs/research/no-fake-other-modules/loom-landing.md`
- `cmd/lym#fileLengthRatchet`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**Uses:**
- `internal/fabricengine/builderbudget_test.go`
- `internal/testkit/scankit#RequireFixtureBuilderCap`
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/loomcli#TestLandingDeps_EveryFieldPopulated`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`

**After:**
- `2-landingcore-finalize-steps`
- `3-landingcore-queue-choices`
- `4-landingcore-gate-fixer-choices`
- `5-landingcore-owner-preverify`
- `6-landingcore-prreview-choices`
- `7-landingcore-guard-premerge-align`
- `8-landingshed-rig-flow`
- `19-redundancy-reports`

**Intent:**
Cut `internal/landingshed`'s narrow tests (D1, D4, D7) by the saved redundancy report `.scratch/test-redundancy-test-cut-landing-fabric-landingshed.md`.
This card touches the package's `_test.go` files, its `doc.go`, and production code only by deleting what nothing calls after the cut (`PATTERN-test-only-code`).

1. Delete a test when a `landingcore` row of cards 2 to 7, a kept tier0 row of the pure functions D2 keeps or the flow of card 8 holds its rule;
   when it re-checks a rule a lower package tests (`verifytree`, `gateslot`, `mergeresolve`, `parentlock`, `landingqueue`);
   when it pins the wording of a message, refusal, help or template; or when it pins one past finding a row or flow now covers (D7).
   Only the report's removable set goes together; any other candidate is judged on its own.
   A test whose rule no row or flow holds yet stays.
2. Keep, as tests of standing fakes or of wiring no flow reaches (D4, D6):
   the tests over `fakeFixerSeats`, `shedfake.MergeShuttle`, `fakePullRequestAPI` and the conflict paths of the resolvers;
   `finalize_gate_test.go` and `finalize_pr_test.go` with `recordingParentMerger`; `finalize_gate_test.go` and `prreview_wait_test.go` with their git closures; `prreview_wait_test.go` with `fakeVerifyTree`;
   the batch take, narrowed gate, gate pass and ledger hand-off wiring tests in `finalize_gather_test.go`, `finalize_gate_test.go`, `finalize_test.go`, `finalize_handoff_test.go` and `verifygate_integration_test.go`;
   `finalize_integration_test.go` with its `shedfake.MergeShuttle` use; and `prreview_session_test.go` over `prSessionWorld`.
   No kept test gains a case.
3. Delete each stand-in D4 removes that no kept test builds on: the git closures, `recordingParentMerger`, `fakeVerifyTree` and the scripted resolvers on their non-conflict paths.
   The always-alive `parentlock.Store` of `newTestDeps` stays under `newTestDeps`, for the kept tests of step 2 alone, as D4 keeps a removed stand-in that a kept wiring test builds on.
   Delete every hub or repository builder outside `broadrig_test.go` bar those kept tests build on, and every helper or export nothing uses after the cut (D5).
4. `builderbudget_test.go` (tier0, package `landingshed_test`), modelled on `internal/fabricengine/builderbudget_test.go`:
   `TestLandingshedTests_StayWithinTheBuilderCallCap` calls `scankit.RequireFixtureBuilderCap` over `internal/landingshed` with `builderCallCap` set to the count the package's test files hold after this card (the `0` is a placeholder for that count),
   advising a `landingcore` row or a step of the local-landing flow. It adds under 0.3 seconds to one tier0 run.
5. `internal/landingshed/doc.go` gains a paragraph on the rig, the flow, the core rows in `internal/landingcore` and the kept standing fakes, naming no deleted fake.
6. In `docs/research/no-fake-other-modules/loom-landing.md`'s `landingshed` section (D11): the row of each stand-in this card deletes says done and names what replaced it (a `landingcore` row, a kept tier0 row or the flow);
   the rows of `recordingParentMerger`, the git closures, `fakeVerifyTree` and the always-alive store say each is removed elsewhere and kept only for the named tests of step 2,
   the always-alive store's row naming the kept tests in `finalize_test.go`, `finalize_gate_test.go`, `finalize_handoff_test.go`, `finalize_pr_test.go`, `verifygate_integration_test.go` and `finalize_integration_test.go` (through `newFinalizeAt`);
   the rows of `fakeFixerSeats`, `shedfake.MergeShuttle`, `fakePullRequestAPI` and the scripted resolvers' conflict paths stay, naming the tests each is kept for;
   and the `fakePRSessions` row is marked done, replaced by `prSessionWorld` over `tmuxrec`.
7. When a deletion shortens `internal/landingshed/finalize.go`, lower its entry in `cmd/lym#fileLengthRatchet`, or remove it at 1000 lines or fewer.
8. Add a `### landingshed` part to the figures file's `## Deleted tests`, naming for each deleted test file the row or flow step holding each rule it proved, or why it guards nothing (D7).

**ImpactSummary:** Test-only across internal/landingshed's test files and doc.go, plus its inventory rows and the ratchet entry; production changes only by deleting code nothing calls after the cut.

**Commit:** 20: Cut landingshed's narrow tests to the core rows and the landing flow
