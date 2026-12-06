```yaml
lens: code-tests
outcome: reported
```

## code-tests lens report

**Critical behaviours and the test that pins each**

| Behaviour | Test that pins it |
|---|---|
| `decideQueueAction`: a landed outcome whose commit the parent dropped is cleared and the run leads | `TestDecideQueueAction_PicksWhatTheRunDoesWithItsEntry`; live phase `ALandedCommitTheParentDroppedIsLandedAgain` |
| `leadsBatch` and `decideLead` | `TestLeadDecision_RunLeadsABatchOnlyWhenNothingBarsIt`; live `ALeaderWhoseFixerChangePassedItsPreVerifyLandsAWaiterInOneBatchGate` |
| A leader that holds a fixer change is kept out of batches: its outcome is set Failed before the fix review | **none** (F2) |
| Chain leave-out (`chainFacts`): conflict, held, a member's fixer change | `TestChainFacts_MarkEachRunTheChainLeavesOut`; live `AMemberConflictingWithTheChain…` |
| `stepAfterBisection`: give up, end or rebuild | `TestStepAfterBisection_PicksWhatLeadBatchDoesNext`; live bisect phases |
| An unjudged gate (memory pressure) in the middle of a bisection halts rather than blaming or landing (`finalize_batch.go:520`) | **none** (F3) |
| A unjudged first batch gate halts (`finalize_batch.go:469`) | `TestJudgeBatchGate_VerdictPerResult` rows only; the live routing is gone (see F3) |
| `markRecords`: a failed read holds the entry's records commit | `TestMarkRecords_HoldsTheEntrysRecordsWhenTheReadFailed`; the live ledger check is gone |
| Member leave-out facts read from a real hub through loomcli's `memberLandingDeps` (pause, owner gone, task moved, behind origin, foreign parent, origin ended or elsewhere, pull-request rule, unreadable mode, homeless pair) | **none** (F1); only the pure `memberMayLand` and `memberStands` rows remain |
| `decideParentPush`: newest unblocked tip; the beam parent is held back whole | `TestDecideParentPush`; live `TestParentPush_*` flows |
| A landing commit removed from the parent is never pushed by SHA (the `p.Carries("", tip)` read) | `TestDecideParentPush` row only; the live check is gone (F4) |
| `OldestHeldRecords`: an earlier records commit stays held while origin lacks it | `TestOldestHeldRecords`; live `ALandLocallyCallWaitsForThePairPushLockAndKeepsTheHeldRecords` |
| `NewestReplacedRecordCommit`, including the snapshot edge fixed in 2f48ed762 | `TestNewestReplacedRecordCommit` row `ANewestNamingCommitNotAfterTheSnapshot…`; live `TestRecordHistory_OverRealCommits` |
| `StoredRecordStartRefusal`: the first-start gate | `TestStoredRecordStartRefusal`; live steps of `TestLoomVerbsOverABadReedPair` |
| Origin-record self-heal | `TestSeedAndCommitBootstrap_CommitsAnOriginRecordLeftUntracked` |

**Findings**

- **F1 — MEDIUM, design.** Location: `internal/loomcli/finalize_queue_batch_test.go`. Since `TestFinalizeQueue_LeavesOutAMember` and `ABatchTakesAtMostItsSizeInJoinOrderAndSkipsWhoCannotJoinIt` were deleted, no test drives loomcli's `memberLandingDeps` reading each leave-out fact from a real hub. A break there would land a paused, dead-owner, moved, foreign-owned or behind-origin member's work. The `memberMayLand` and `memberStands` rows decide over hand-built facts and never reach the reads. Evidence: deleted test at diff 009 lines 10–162 and diff 008 lines 792–827; a grep finds no pause, orphan or homeless setup in `finalize_queue*_test.go`; `landingdeps.go:230`.
- **F2 — MEDIUM, design.** Location: `internal/loomcli/finalize_queue_integration_test.go`. Nothing replaced `ARunWithAFixerChangeLeadsNoBatch`. That test checked that the leader's own entry gets the Failed outcome before the unlocked fix review, so it stays out of other batches, and that the waiter is left alone. `decideLead` rows only cover "does not lead". Evidence: deleted at diff 005 lines 555–573; `recordFixerChange` is now called only for the member `fixed` (`finalize_queue_batch_test.go:155`).
- **F3 — MEDIUM, design.** Location: `internal/landingshed/finalize_batch.go:520`. No test pins `bisectBatch`'s halt on an unjudged gate in the middle of a bisection. `stepAfterBisection` takes no unjudged input, and the live memory-pressure rows were deleted. If that branch broke, an unjudged prefix could be recorded as passed and land. Evidence: deleted rows at diff 009 lines 458–495; `stepAfterBisection` signature at diff 002 line 154.
- **F4 — MEDIUM, design.** Location: `internal/runpusher/parent.go` (`pushParent`, `candidate.carried`). The only live test of the removed-landing-commit case, `ALandingCommitRemovedFromTheParentIsNotPushed`, was deleted. No test now reaches the `p.Carries("", tip)` read that keeps a commit the parent dropped off origin. The pure row hand-sets `carried`. Evidence: deleted at diff 012 lines 17–31; row in `parent_decide_test.go` "ALandingCommitRemovedFromTheParent…".
- **F5 — LOW, design.** Location: `internal/loomcore/beammembers_test.go`. `TestMemberPairNames` and `TestReceiverWorktrees` repeat what `TestBeamHub_DecisionSeamsAndTheProjectRecordCommit` already asserts: the member with a pair and the forked pair are chosen, the member with none is not, and a project record reaches the beam plus every member while a discussion record reaches the target alone. Fold the live assertions into the tier0 rows, or drop the duplicates. Evidence: `projectrecord_integration_test.go:83–114`.
- **F6 — LOW, design.** Location: `internal/runpusher/parent_decide_test.go:114,184`. `TestParentOwnedRefusalNamesTheAdoptOfItsSubject` and `TestDroppedRefusalNamesTheRebaseAndThePushStep` are one test per refusal. Both refusals are already reached by `TestParentPush_PlainRunsOnThePrime`, through `requireRefusal("lym adopt root", …)` and `requireRefusal("rebase", …)`. Fold them into `TestDecideParentPush` rows or drop them. Evidence: diff 011 lines 37–45 and 107–119.
- **F7 — LOW, design.** Location: `internal/runpusher/parent_decide_test.go:139`. `TestLedgerEntryAfterASettleOrADropOwesTheHandOverOfARunOwnedElsewhere` is a per-helper test of `settleLandingOwedElsewhere` and `dropLanding`. The public-surface flows already cover both through `requireHandedOver`: `APassHandsOverALandedRunTakenOverOnOriginAlone` and `ADroppedRunOwnedElsewhereIsResetAndHandedOver` in `TestParentPush_BeamRunsOnThePrime`. Evidence: diff 011 lines 656–691.
- **F8 — LOW, design.** Location: `internal/loomcore/disagreeingseed_test.go`. `TestDisagreeingSeedRefusal` is a one-refusal test whose way forward is already asserted by the live step "step refuses a seed of the wrong parent with the unseeded kind and a way forward" in `TestLoomVerbsOverABadReedPair`. Evidence: diff 017 lines 579–631.
- **F9 — LOW, design.** Location: `internal/loomcli/aheadawait_integration_test.go` (the refusals table). The five live refusal steps re-check how commits are grouped, which `TestHeadAheadWording` now pins at tier0. The live table could keep one step per fact read (dirt, own commit, a parent commit read through `IsAncestor`, the owed-landing record) instead of every combination; "own over a hand commit" is already a `TestHeadAheadWording` row. Evidence: diff 001 lines 107–198; diff 002 lines 670–674.
- **F10 — LOW, design.** Location: `internal/loomcore/peerrecipe_test.go`. `TestProducerRow` repeats the row-number coverage `TestPeersVerb` already asserts per recipe (darn-peer, pawl-peer, a blocked peer, a running peer with row 0). Fold it into that test or drop it. Evidence: `peers_test.go:128–137`.
- **F11 — LOW, design.** Location: `internal/runpusher/parent_decide_test.go`, row `ABeamParentIsHeldBackWholeByARunOwnedElsewhere`. The row is partly tautological: its `wantWays` is `owned.wayForward`, computed by `ownerBlocker`, the same helper the code under test uses. Use the literal, as the row above it does. Evidence: diff 021 lines 286 and 334.

**Tool calls**

1. A grep of the test files for `recordFixerChange`, pause, orphan and homeless setup, and for runpusher tests outside `parent_decide_test.go` that reach the refusal helpers. My context did not show whether any remaining test drives the leader fixer-change path or the member-fact wiring.

No throwaway repositories created.
