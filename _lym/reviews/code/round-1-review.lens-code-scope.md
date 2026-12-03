```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens).

**Decisions** (the board entry's `## Goal`; the record has no `Added after Discussion` entries):
- G1: move the take rules (`takeBatch`, `batchMember.stands`) into pure functions with tier0 table tests.
- G2: move the bisect rule (`bisectBatch`) into pure functions with tier0 table tests.
- G3: keep loomcli's batch as the one flow test.
- G4: the gap the entry names under Seen. No test runs a batch where only one member is left out and shows the others still land.

**Per change:**
- C1. `standFacts`, `memberStands`, and the rewrites of `stands` and `atEntryHead` (`finalize_batch.go:29-80`): traces to G1.
- C2. `takeBatchEntries` and the `takeBatch` rewrite that passes it the read callback (`finalize_batch.go:82-152`): traces to G1.
- C3. `batchGateVerdict` and `judgeBatchGate` (`finalize_batch.go:154-180`), used in `bisectBatch`: traces to G2, since it is the verdict step inside the bisect rule. `leadBatch` also switches on it (`finalize_batch.go:285-301`). Its semantics are unchanged, and that edit is forced so both sites share one verdict.
- C4. `chainBisection` and the `bisectBatch` loop rewrite (`finalize_batch.go:182-222, 319-341`): traces to G2.
- C5. Four tier0 table tests (`finalize_batch_test.go`), one each for `memberStands`, `takeBatchEntries`, `judgeBatchGate` and `chainBisection`: trace to G1 and G2.
- C6. The test file's header rewrite: forced by C5.
- C7. Commit 2ca597469 rewraps only comments the range itself added (`memberStands`, `chainBisection`, the test header): forced by C1, C4 and C6.

**Per decision:**
- G1 is built by C1, C2 and C5.
- G2 is built by C3, C4 and C5.
- G3: kept. The diff adds and changes no loomcli test.
- G4: partly built. C5's take-rule row `OneRunLeftOutOthersTaken` only shows that a run failing `stands` is passed over when the batch is taken. Nothing covers a run the judge rule leaves out at landing while the others in the same batch still land.

**Findings:**
1. LOW, class `scope`, `internal/landingshed/finalize_batch_test.go` (the `OneRunLeftOutOthersTaken` row). The entry's named gap (G4) is closed only at the take stage. A member left out at landing by its own judge cause alone goes through `landPrefix`, which sets `leftOut`, then the chain is rebuilt and the rest land. That path still has no test with exactly one member left out. The existing flow test `TestFinalizeQueue_LeavesOutAMember` / `ABatchLeavesOutEveryMemberThatCannotLandAndLandsTheRest` leaves out many members at once.
   - Evidence: decision-record.md:12-13 (the gap); finalize_batch.go:639-663 (the landing-stage left-out path); finalize_queue_integration_test.go:1693-1813 (the existing many-member subtest).
   - Severity is LOW because the Idea (decision-record.md:17-18) asks only for the pure functions and keeping the flow test, not explicitly for closing this gap.

No change in the diff traces to no decision, and no `Pattern-Departure:` trailer appears in the range.

I created no throwaway repositories.

Tool calls:
- `git show --stat` and `git show 2ca597469`: to see what the rewrap commit changed, because my context had only the whole-range diff.
