# loomcli queued-Finalize tests as four flows over registered templates

`internal/loomcli`'s fourteen queued-Finalize and index-row tests started about two thirds of the package's git processes,
21,546 of 32,424 in one traced call.
Each added its runs one by one through fabric,
and they proved over real git most of the queue rules that `internal/landingshed`'s pure tests already hold.
This change keeps four flows that prove what only real git shows,
and moves the three rules that had no pure test into `internal/landingshed`.

## What changes

- **Four flows** replace the fourteen tests:
  `TestFinalizeQueue_ARunLandsAlone`, `TestFinalizeQueue_ABatchLandsItsRuns`, `TestFinalizeQueue_AFailedBatchBisects` and `TestFinalize_IndexRowOverRealParents`.
  Each copies a `hubforge.Registration` of its own that holds every run its steps land, so no step adds a run through fabric.
  `newRegisteredRunsFixture` in `runshub_helper_test.go` builds a parent fixture over such a registration.
  The queue hub takes its stencils from the per-binary cache (`seedStencilCopies`) instead of `stencilkit.Seed` per hub.
  Each step starts with the parent pushed, as the old phases' run setup did.
- **Three critical effects stay as named steps**: a parent lock released during the batch gate moves nothing
  (`AParentLockReleasedDuringTheBatchGateMovesNothing`), a landing the parent dropped lands again
  (`ALandedCommitTheParentDroppedIsLandedAgain`), and a gate that leaves a file the restore refuses stays stuck with its marker
  (`AGateLeavingAFileTheRestoreRefusesIsStuckWithTheMarkerKept`).
- **`internal/landingshed`** gains three pure decisions, each with a tier0 test, called by the code they came from:
  - `mayBuildChain` decides how often `leadBatch` builds its chain before it gives the batch up and the leader lands alone.
  - `decideHandOff` (new file `finalize_handoff.go`) decides whether a landed run records its landing in the push ledger
    or commits its records itself, and whether it writes the board's done itself.
    Both `landPrefix`, for each batch member, and `pushParent` call it.
  - `queueUpkeepOrder` gives the order of the queue upkeep a parent lock holder makes in step 1b2a of `landUnderLock`:
    the backstop before the prune.
    `runQueueUpkeep` in `finalize_queue.go` makes those writes in that order, with the error texts the inline code had.

  None changes behaviour.
  `finalize.go` shrinks by six lines, and its entry in `cmd/lym/filelength_test.go`'s ratchet drops from 1711 to 1705.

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
| A move whose leader died gets its landings before any entry is pruned | `TestQueueUpkeepOrder_BackstopsBeforeItPrunes` (new) |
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
the hand merge, the hand squash after a halted gate, a task with no net change, the squash with no trailer,
a resume whose merge makes a new commit, and the dispatch of the upkeep order in `runQueueUpkeep`.

## Design decisions

- The dead-leader prune wait becomes `queueUpkeepOrder`, an order of two store writes rather than a decision over facts.
  Its halves are tier0 store tests in `internal/landingqueue` already:
  `TestStore_Backstop` gives a dead mover's landed runs the landed outcome, and the prune row keeps an entry that has an outcome.
  `TestQueueUpkeepOrder_BackstopsBeforeItPrunes` pins that order through the literal list, faking no store seam.
- The held, rewritten and dropped classification stays in `decideQueueAction`, which is pure and table-tested.
- The member that conflicts with the chain also commits its own work file beside the conflicting one,
  since every run of a template carries its work commit;
  the check that the parent lacks that file holds either way.

Of the speed-study decisions D1 to D10, this change carries:

- D1, the 6 s bound per flow alone and the traced git process count, for its own flows;
- D2, the rule that each phase of a cut test becomes a kept flow step or a pure test row,
  for its own flows only and with three of its four critical effect kinds as named steps;
- D3, rules with no pure test moved to pure functions with tier0 rows in their owning package, its `internal/landingshed` part;
- D4, queued Finalize as four flows, in full;
- D7, one registered template per flow start state with stencils from the per-binary cache, for the queue hub;
- D10, the study's preamble and `docs/research/README.md` entry updated with what the change acted on and its figures.

Later changes carry the rest of D1, D2 and D7.

## Figures

From `lym gate test --wait --no-carry --host local --tier 1 ./internal/loomcli -- -count=1 -v`, with no other test run in any call's span:

- Git processes in one traced call: 32,424 before, 16,063 after.
  The queue tests started 21,546 before and the four flows 3,543 after;
  the four new templates add about 1,940 to the builds outside any test.
- Each flow alone, with `-run`, at a load of 11.2 to 11.4 on 12 cores: lone run 2.33 s, batch 3.35 s, bisect 2.36 s, index row 2.36 s.
- The package at tier1 after the change: 14.7 s at a load of 11.4.
  No untraced call measured the package before this change, so this figure has no before figure to compare with.

## To check by hand

- With the leave-out causes and bisection stops held only by pure tests, a regression in how `lym loom` wires a leave-out cause
  or a bisection stop into Finalize shows only at a real landing.
- The study's preamble in `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` and its `docs/research/README.md` entry
  say two rules moved to pure functions (the README) or name only the rebuild give-up and the hand-off (the preamble);
  the diff moves a third, the queue upkeep order.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
