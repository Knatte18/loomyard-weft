```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Answer key.** The answer key is the decision record alone, and it has no `Added after Discussion` entries. Its goal points, from `## Goal`:
- **G1:** Find the tests that build a hub, pair, repository or worktree per test or subtest, and fold them into a few ordered flows.
- **G2:** Reuse one fixture across steps where a step resets only the state it asserts on; a failed step ends its flow.
- **G3:** Keep every rule the deleted tests checked, as a row or a step.
- **G4:** Change no production code beyond what a shared fixture needs.
- **G5:** If a fold sheds little, say so in the change description and land only what clearly cuts cost.
- **G6 (Measure):** State processes, git calls and top-level tests before and after: tier2 baseline before, one farm tier2 call after.

**Per change:**
- **C1:** `TestPreflight_Scenario` is rewritten to build one hub with pair-a and pair-b. It runs a steps table: held lock, unparseable config, stale stamp, clean, dirty. A loop returns on the first failed step. This replaces `TestPreflight_StaleStampReconcilesBeforeTheCleanCheck` and both subtests of `TestPreflight_ReconcileFailureWarnsAndGoesOnToTheCheck` (diff lines 106–264). Traces to G1 and G2, and to G3 for the moved reconcile rules.
- **C2:** The hub-backed cancelled-context step is dropped (diff lines 45–58). Traces to G1 and G3: every assertion it made is held word for word by the existing tier0 `TestCall_CancelledAtEntryReturnsErrorNotStuck` (`preflight_test.go:55-69`). Both call `Call` on a cancelled context and assert a non-nil error and neither Done nor Stuck. `entryErr` returns before any hub work (`preflight.go:234-236`), so the hub fixture added nothing to that rule.
- **C3:** The `requireNoStamp` helper is added and `deleteBoardLensesDefault` is inlined into the stale-stamp step (diff lines 93–104, 172–173). Forced by C1.
- **C4:** The file header and the `TestPreflight_Scenario` doc comment are rewritten, and the in-table "relies on being last" comment is added (diff lines 6–12, 107–121, 187). Forced by C1, since the file now covers one hub and the reconcile steps.

**Per goal point:**
- **G1:** Built by C1 and C2. No other test in the package builds a fixture: all other `Test` functions are tier0 over `t.TempDir()` or in-memory reports (`preflight_test.go`, `findings_test.go`, `wayforward_test.go`).
- **G2:** Built by C1. The step loop returns on failure (`preflight_integration_test.go:171-175`). The lock step releases its lock by `defer` and the config step reverts its commit (lines 112, 125).
- **G3:** Built by C1 and C2. Every assertion of the deleted tests is still made, either as a step of the flow or by `TestCall_CancelledAtEntryReturnsErrorNotStuck`.
- **G4:** Holds. The range's only commit changes only `internal/preflightshed/preflight_integration_test.go` (diff stat, one file).
- **G5:** Holds. The summary says the fold sheds less because the package built only four hubs, and the change lands a measured cut.
- **G6:** Holds. The summary's table gives 225→170 processes and git calls and 10→8 top-level tests. `lym gate report` shows the tier2 baseline at 225/225 and the latest tier2 count at 170/170. Its tier2 call ran 39 tests, 39 passed, matching the summary.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point is built.

No tool calls were made and no throwaway repositories were created.
