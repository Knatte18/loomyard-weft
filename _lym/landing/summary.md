# loomcli queued-Finalize tests as four flows over registered templates

`internal/loomcli`'s fourteen queued-Finalize and index-row tests started about two thirds of the package's git processes.
Most of that went on adding runs one by one through fabric, and they proved over real git the same queue rules that `internal/landingshed`'s pure tests already hold.
This change keeps four flows that prove what only real git shows,
and moves the two rules that had no pure test into `internal/landingshed`.

## What changes

- **Four flows** replace the fourteen tests:
  `TestFinalizeQueue_ARunLandsAlone`, `TestFinalizeQueue_ABatchLandsItsRuns`, `TestFinalizeQueue_AFailedBatchBisects` and `TestFinalize_IndexRowOverRealParents`.
  Each copies a `hubforge.Registration` of its own that holds every run its steps land, so no step adds a run through fabric.
  The queue hub takes its stencils from the per-binary cache (`seedStencilCopies`) instead of one stencil reconcile per hub.
  Each step starts with the parent pushed, as the old phases' run setup did.
- **Three critical effects stay as named steps**: a parent lock released during the batch gate moves nothing
  (`AParentLockReleasedDuringTheBatchGateMovesNothing`), a landing the parent dropped lands again
  (`ALandedCommitTheParentDroppedIsLandedAgain`), and a gate that leaves a file the restore refuses stays detached with its marker
  (`AGateLeavingAFileTheRestoreRefusesIsStuckWithTheMarkerKept`).
- **`internal/landingshed`** gains two pure decisions, each with a table test, called by the code they came from:
  - `mayBuildChain` decides how often `leadBatch` builds its chain before it gives the batch up and the leader lands alone.
  - `decideHandOff` decides whether a landed run records its landing in the push ledger or commits its records itself,
    and whether it writes the board's done itself.
    Both `landPrefix`, for each batch member, and `pushParent` call it.
  Neither changes behaviour. `finalize.go` keeps its line count.

## Where each old phase went

| Old phase | Now |
|---|---|
| Lone landing under the lock with its gate record and index row; non-squash trailer merge and its entry; dropped landing landed again; failed entry removal keeps Done | Kept steps of the lone-run flow |
| Pull-request landing with no entry and one merge | Kept as the index-row flow's trail step |
| Batch of three with one chain gate; member conflicting with the chain; parent moved during the gate; lock released during the gate | Kept steps of the batch flow |
| Third run fails and the first two land; culprit leader sent to its fixer; restore that refuses a stray file | Kept steps of the bisect flow |
| Trail landing's row; hand squash with a commit on top; resume leaving a byte-identical row | Kept steps of the index-row flow |
| Parent moved at every batch gate | `TestMayBuildChain_GivesTheBatchUpAfterItsRebuilds` (new) |
| Pushes skipped write no ledger landing | `TestDecideHandOff_SkipsTheLedgerWhenPushesAreSkipped` (new) |
| Every leave-out cause, chain shorter than two, held and conflicting members | `TestMemberMayLand_LeavesOutEveryCause`, `TestMemberStands_LeavesOutEveryCause`, `TestTakeBatchEntries_TakesStandingRunsInJoinOrder`, `TestChainFacts_MarkEachRunTheChainLeavesOut` |
| Runs joining while a gate is young | `TestJoiningRun_StopsTheGateForTheFirstNewLiveRunWithNoOutcome`, `TestLeaderTakesRun_LeavesTheRunToAHoldersGateThatJudgesOrCanStillTakeIt` |
| Budget-only chain or prefix, memory pressure stops, bisection steps | `TestJudgeBatchGate_VerdictPerResult`, `TestChainBisection_FindsFirstFailingCommit`, `TestStepAfterBisection_PicksWhatLeadBatchDoesNext` |
| Fixer change or pre-verify deciding the lead | `TestLeadDecision_RunLeadsABatchOnlyWhenNothingBarsIt` |
| Held, rewritten and dropped landed outcomes; failed and conflict entries | `TestDecideQueueAction_PicksWhatTheRunDoesWithItsEntry`, already pure, left where it is |
| A commit made after the landing lands again | `internal/landingqueue`'s `JoinKeepsLandedOnlyForTheSameHead` row |
| Spent fixer attempts | `internal/landingshed`'s gate-and-fixer table |

Given up, with no test over real git left: the merge-in mode's true merge, a conflict session run with the lock freed,
the lock retake after a session, the backstop seams over a missing upstream, a pruned tracking ref and a missing commit,
the locked tip read finishing a standing mark, a failed mode read, a parent dirtied during the gate and an owner changed during it,
a resumed detached worktree, a backstop that cannot write, the queue directory that is a file, the flaky batch gate,
the ignored-output restore, an earlier held records commit, a second batch during a culprit's fixer, a culprit whose fix passes,
the hand merge, the hand squash after a halted gate, a task with no net change, the squash with no trailer and a resume whose merge makes a new commit.

## Design decisions

- The dead-leader prune wait gets no new function.
  Its halves are pure tests in `internal/landingqueue` already:
  `TestStore_Backstop` gives a dead mover's landed runs the landed outcome, and the prune row keeps an entry that has an outcome.
  What stays unproven is the Backstop-then-Prune call order in step 1b2a of `landUnderLock`, an order of two store writes rather than a decision over facts.
- The held, rewritten and dropped classification stays in `decideQueueAction`, which is pure and table-tested.
- The member that conflicts with the chain also commits its own work file beside the conflicting one, since every run of a template carries its work commit;
  the check that the parent lacks that file holds either way.

Of the decisions this change follows it carries D2 and D4 in full, the `internal/landingshed` part of D3, the queue hub's part of D7,
the flow bound and git process count of D1, and D10.

## Figures

From `lym gate test --wait --no-carry --host local --tier 1 ./internal/loomcli -- -count=1 -v`, with no other gate run in any call's span:

- Git processes in one traced call: 32,424 before, 16,063 after.
  The queue tests started 21,546 before and the four flows 3,543 after; the four new templates add about 1,940 to the builds outside any test.
- Each flow alone, with `-run`, at a load of 11.2 to 11.4 on 12 cores: lone run 2.33 s, batch 3.35 s, bisect 2.36 s, index row 2.36 s.
- The package at tier1 after the change: 14.7 s at a load of 11.4.
  No untraced call measured the package before this change, so this figure has no before figure to compare with.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
