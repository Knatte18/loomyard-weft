```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in c096833ec..HEAD to the Goal points of the board entry. The answer key is the decision record alone: it has no `Added after Discussion` entries and no `## Rulings`, `_lym/plan` does not exist, and no commit carries a trailer.

**Per change → what it traces to**
- **C1:** `mayBuildChain` (`internal/landingshed/finalize_batch.go:381-386`), its call in `leadBatch` (`:432`) and `TestMayBuildChain_GivesTheBatchUpAfterItsRebuilds` (`finalize_queue_test.go`). Traces to the Goal's "pure functions … for the four D3 rules", rebuild give-up.
- **C2:** `decideHandOff` and `landingHandOff` (`internal/landingshed/finalize_handoff.go`), the calls in `landPrefix` (`finalize_batch.go:945`) and `pushParent` (`finalize.go:1113`), and `TestDecideHandOff_SkipsTheLedgerWhenPushesAreSkipped`. Traces to the Goal's ledger skip.
  - The `pushParent` call covers the member half of the old phase `WithPushesSkippedABatchWritesNoLedgerLanding`, so it falls inside the rule.
  - The `pushParent` doc-comment edit (`finalize.go:1101`) is forced by C2.
- **C3:** the header lines of `finalize_queue_test.go`. Forced by C1 and C2.
- **C4:** the four flows: `TestFinalizeQueue_ARunLandsAlone`, `TestFinalizeQueue_ABatchLandsItsRuns`, `TestFinalizeQueue_AFailedBatchBisects` and `TestFinalize_IndexRowOverRealParents`. Includes cutting the fourteen tests and the helpers left unused, and the `enqueue` and `recordLandings` trims. Traces to the Goal's four tier1 flows and D2's step rule with three named critical steps.
  - The three critical steps are `AParentLockReleasedDuringTheBatchGateMovesNothing`, `ALandedCommitTheParentDroppedIsLandedAgain` and `AGateLeavingAFileTheRestoreRefusesIsStuckWithTheMarkerKept`.
- **C5:** `queueRun`, `plainRuns`, `queueTemplate`, `newQueueTemplate`, the per-flow template vars, and `newQueueHub` using `seedStencilCopies` instead of `stencilkit.Seed`. Traces to the Goal's D7 rule: one registered template per flow start state, stencils from the per-binary cache.
- **C6:** the `newRegisteredRunsFixture` split out of `newRunsFixture` (`runshub_helper_test.go:68-81`). Forced by C5.
- **C7:** commit fedf11554, where `phase` pushes the parent at each step start. Forced by C5, since runs now come from the template instead of `addWorked`, which pushed first.
- **C8:** the outcome text in `docs/research/README.md` and the `report.md` preamble. Traces to the Goal's D10 update and its figures (D1 git process count and flow times).
- **C9:** the change description's line naming which decisions it carries (`_lym/landing/summary.md`). Traces to the Goal's D11 ask. It is not a diff hunk.

**Per Goal point → the changes that build it**
- **Four flows at tier1, each over its own registered template, adding no run, each ≤ 6 s alone:** C4, C5, C6, C7. The figures for the bound are in C8.
- **D2's step rule with three critical steps as named steps:** C4.
- **D7 for the queue hub:** C5, C6.
- **D3 rebuild give-up:** C1.
- **D3 ledger skip:** C2.
- **D3 held/rewritten/dropped classification:** no change. The Goal's Takes text licenses leaving it in the pure, tier0-tested `decideQueueAction` (`finalize_queue.go:109`, tested by `TestDecideQueueAction_PicksWhatTheRunDoesWithItsEntry`). This is not a gap.
- **D3 dead-leader prune wait:** no change. This is a gap; see finding 1.
- **D1 traced git process count and flow times:** C8, plus the summary's figures.
- **D10 study preamble and README entry:** C8.
- **D11 change description naming D1–D10:** C9.

**Unrequested scope:** none found. Every hunk traces to a Goal point or is forced by one.

**Findings**

1. **BLOCKING · class scope · `internal/landingshed/finalize.go:571-580` (step 1b2a).**
   No pure function holds the dead-leader prune wait, though the Goal asks for one.
   - **What the Goal asks:** Delivers asks for "pure functions in internal/landingshed for the four D3 rules D4 names, with tier0 table rows, called by the code they came from". Exports names "the dead-leader prune wait … called in production by … step 1b2a in finalize.go".
   - **What the diff does:** step 1b2a still calls `Queue.Backstop` then `Queue.Prune` inline, with no extracted function and no tier0 row. Only `mayBuildChain` and `decideHandOff` were added.
   - **No exemption covers it:** the record has no `Added after Discussion` entry or ruling for this. The Goal's keep-in-place clause covers only the classification rule.
   - **Why it matters:** the summary's "Design decisions" admits the gap. The flow that pinned this order, `AMoveWhoseLeaderDiedGetsItsLandingsBeforeAnyEntryIsPruned`, was cut (`finalize_queue_landing_test.go`, old lines 872-902). So nothing now pins the Backstop-then-Prune order.
   - **Fix:** either extract the order as a landingshed decision with tier0 rows that step 1b2a calls, or take the deviation to the parent for an `Added after Discussion` entry.

2. **LOW · class scope · `_lym/landing/summary.md`, the last paragraph of "Design decisions".**
   The description says the change carries "D4 in full" and "the internal/landingshed part of D3". D4's list of rules D3 extracts includes the prune wait, which the diff does not extract (finding 1). So "in full" overstates what the diff carries.
   - **Fix:** name the prune wait as not carried, or carry it.

Tool calls:
1. grep of `decision-record.md` for `Added after Discussion` and `## Rulings`, `ls _lym/plan`, and `git log` trailers over the range. My context had not confirmed the absence of amendments, rulings, a plan directory or trailers.

I created no throwaway repositories.
