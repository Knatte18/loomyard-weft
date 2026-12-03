```yaml
lens: code-scope
outcome: reported
```

**Per change → decision**

- C1. Runs hub template (`runshub_helper_test.go`'s `newRunsFixture`; `newQueueHub`, landlocally and parentpush fixture swaps) → the goal's Why ("gives it the same cut, under `PATTERN-test-speed`'s Test economy") and G2's speed purpose. It cuts fixture cost rather than merging narrow tests into broad ones, but it is test-only and serves the stated time cut, so it is not unrequested scope.
- C2. Leave-out causes merged into `ABatchLeavesOutEveryMemberThatCannotLandAndLandsTheRest` → G2.
- C3. Three-run batch absorbs `EachRunRecordsItsOwnLandingCommit` and `ABatchOfTwoRunsNamesEachRunsOwnChainCommit` → G2 (partly conflicts with G4, see F2).
- C4. Plain-landing row/kept-tip assertions moved into `TestFinalizeQueue_LandsOneRunAlone`, `APlainLandingNamesItsCommit…` deleted → G2.
- C5. Conflicting and held members share one batch → G2.
- C6. Four beam hub tests → `TestBeamHub_DecisionSeamsAndTheProjectRecordCommit` → G2.
- C7. Commit 1d0342943 comment re-breaks → forced by C1–C6 (comment lint).

**Per decision → changes**

- G1. Measure before (3 runs, median) → change description Measurements table (not diff).
- G2. Replace narrow process-starting tests with a few broad flow tests, one per family → C2–C6 (C1 supporting).
- G3. A rule whose corners need tests moves into a pure function/table at tier 0 → **none** (see F1).
- G4. Keep any test guarding data loss / corrupted state, or pinning a bug that broke before → mostly; the last batch member's index row dropped (see F2).
- G5. Measure after → change description Measurements table.
- G6. Lower/remove `package_budget_exempt` via the parent → no diff change expected; description says lowered to 100 s by the parent in hub config.
- Report (medians, test counts, behaviours no longer reached) → `_lym/landing/summary.md`.
- Added after Discussion "Timing calls and one check run" → process allowance, no diff change expected; description reports 3 before / 3 after runs.

**Findings**

- F1 · MEDIUM · scope · `internal/loomcli` (whole diff) — Goal point G3 is not built: no rule moves into a pure function or tier 0 table. The description defers it because the batch take, judge and bisect rules (`judgeMember` etc.) live in internal/landingshed, which has no tier 0 table tests. The goal limits the move only by "where it does not already live in such a part", and that exception does not apply. The deferral is the writer's own, not a recorded parent decision. Fix: move the judge corners to a pure tier 0 table, or have the parent rule the deferral. Evidence: `_lym/discussion/decision-record.md:16-17`; `_lym/landing/summary.md` Design decisions, third bullet; `internal/landingshed/finalize_batch.go:366-441`.
- F2 · MEDIUM · scope · `internal/loomcli/finalize_queue_integration_test.go:1086-1097` (deleted `ABatchOfTwoRunsNamesEachRunsOwnChainCommit`) — G4 says to keep tests that guard corrupted state. The deleted subtest was the only one asserting the index row of the batch member whose commit is the chain's tip, and that row is a tracked run record (PATTERN-run-records). The merged three-run test asserts the rows of one and two only (:1204-1205), and the description lists the behaviour as no longer reached. Fix: run three's member Finalize too in the merged test and assert `q.requireRow("three", q.wantRow("three", q.rev("HEAD")))`. Evidence: `_lym/discussion/decision-record.md:18`; diff part1 lines 66-76 and 118-122; summary "Behaviours no longer reached".

No tool calls made. No throwaway repositories created.
