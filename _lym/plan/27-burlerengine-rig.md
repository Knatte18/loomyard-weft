# Card 27 — burlerengine-rig

**Edit:**
- `internal/burlerengine#`
- `docs/research/no-fake-other-modules/webster-shed.md`

**Intent:** Put `internal/burlerengine`'s standing fakes and fixtures into one support file, with one copy of each duplicated helper (D3), test files only; no production file changes.

The new support file `internal/burlerengine/rig_helper_test.go`, `untagged`, in package `burlerengine`, takes:
- `fakeShuttle` with its methods, `halfScript`, `fakeHandle` with its methods, `fakeStrandPrefix`, `reviewHalfRole` and `fixHalfRole`, and the engine wiring `newEngineForTest` and `newEngineWith`, from `engine_test.go`;
- the review fixtures `approvedReview`, `blockingReview` and `malformedReview` (`engine_test.go`), and `doneReview` (`review_test.go`), `nitReview`, `decisionReview`, `mixedReview`, `newFixCase`, `gateOf` and `fixInstructionFiles` (`fix_test.go`), and `writeDeclaredPatternRecord` (`review_test.go`), so the engine-flow card can delete `review_test.go` and `fix_test.go` whole;
- one profile builder for `newEngineTestProfile`, `newAssistProfile`, `newValidProfileFixture` and `newComposableProfile`, taking the absolute-paths and rubric choices as options, with `writeFixtureFile`;
- one fan-config fixture for `testClusterFanConfig` and `clusterTestConfig`;
- the stencil seeders `newTestStencilsDir` and `seedEngineWords`.
`seedHubStencils` stays in `smoke_round_test.go`, the `tier3` smoke tests' one seeder.
Every caller moves to the kept helper in the same commit; a folded helper is deleted.
The header comments of `engine_test.go`, `review_test.go`, `fix_test.go` and `assist_test.go`, which name `fakeShuttle`, name the support file; `profile_test.go:21`'s mention of the missing `config_test.go` names the support file too.
`TestMain`'s branch that serves `TestParentAsks_KeptCopiesAcrossProcesses`'s re-exec stays as it is (D3).
`docs/research/no-fake-other-modules/webster-shed.md`'s row naming `fakeShuttle`, `fakeHandle` and `halfScript` in `engine_test.go` names the support file, its verdict kept (D8).
`fakeShuttle` stays a fake until the stand-in inventory's sweep; no new kind of stand-in appears, no test changes what it asserts, and none is removed.
Estimate: 0 seconds added to one `tier0` run.

**ImpactSummary:** Test-only move of burlerengine's fakes and fixtures into one support file, with duplicate profile and config builders folded; production code and other packages are untouched.
