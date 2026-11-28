```yaml
lens: code-tests
outcome: reported
```

Task: for each behaviour the diff adds or changes, name the test row that fails if it breaks (lens code-tests).

**Behaviour → pinning test** (`FQ_` is `TestFinalizeQueue_` in `internal/loomcli/finalize_queue_integration_test.go`)

Queue store, git and fabric
- Entry round trip, unknown key kept, join outcomes, liveness, prune, order, SetOutcome, Remove, mark replace: `TestStore_Entries`
- Backstop write, skip, no entry, unmoved mark, write error: `TestStore_Backstop`
- commit-tree: `TestMergePrimitives` step
- Chain build, MergesClean, MoveCodeTo: `TestBuildLandingChain`, `TestMergesClean`, `TestMoveCodeTo`
- NewestLandingOf newest and not found: `TestNewestLandingOf`; first-parent restriction: none (F9)
- Detached checkout, restore, code push hold-off, branch reads: `TestCheckoutDetached`, `TestRestoreDetached`, `TestPushPairAnchored_HoldsOffTheCodeSideOfADetachedPair`, `TestRunCommitsAhead`, `TestRefusedPushStands`, `TestParentHoldsTaskWork_ReadsTheBranchWhileDetached`
- Marked read with no or pruned upstream: none (F9)
- fabric verbs' backstop: `TestAcquireBranchLock_...`; pruned tracking ref in either `UpstreamLacks` copy: none (F9)

Finalize join and outcomes
- Lock-free merge, gate under lock: `TestFinalize_MergesWithNoLockAndGatesUnderTheLock`, `FQ_LandsOneRunAlone`
- Retake at the front after a freed lock in the same Call: none (F3)
- Entry fields and squash shape: `FQ_EntryAndOutcome` rows; `merge-in` giving TrueMerge: none (F4)
- No entry on GitHub need or failed read, queue write error: same test
- `failed` outcome: same test, `AFailedLeaderLandsAlone`
- `conflict` outcome acted on (leads no batch): none (F2); skipped as member: `ABatchTakesAtMost...`
- Needed session under lock: `AMergeUnderTheLockThatNeedsASession...` (lead precheck only); for a `failed` or `conflict` run: none (F8)
- Backstop in lock pass and tip read, landed skip, entry removal: `FQ_EntryAndOutcome`, `FQ_LandsOneRunAlone`
- Held paths, dropped or moved landing, dead-leader mark: `FQ_ActsOnItsOutcome`
- Detached stop: `FQ_ResumedDetached`; shed restore: `TestLockedCheck_...`, `TestNewShed_...`; detached branch resolve: `TestWireLanding_...`; TaskHead: `TestLandingDeps_TaskHeadReads...`

Batch
- Three land with one gate run, own commits, ledger under lock, parents, records of landings, pushes skipped, flaky gate, size and skips, parent moved, rebuild bound: `FQ_LandsABatch`
- Chain-conflicted member gets `conflict`; chain-held member left out; chain shorter than two lands alone: none (F1)
- Records commit in the mark: fallback pinned; `RecordsToHold` success value from the member: none (F7)
- Member left out (ended, blocker, parent owner, owned elsewhere, behind origin, PR record, paused, moved, dead, no seams): `FQ_LeavesOutAMember`
- Member left out by the resolver's decision or a failed judging read: none (F6)
- Leader's owner checks and lock re-read before the move: none (F5)
- Restore after pass or failure, leftovers: `FQ_LandsABatch`; restore failure Stuck with marker kept: none (F5)
- Dirty parent Stuck: `AParentDirtiedDuringTheGate...`
- Bisection, culprit member or leader, no failure record, memory pressure: `FQ_BisectsAFailedBatch`
- Culprit leader whose fixer succeeds or has no attempts left; unjudged result mid-bisection: none (F10)
- batch_max default, floor, retired key, darn scope: `TestLoadConfig_TemplateDefaults`, `TestConfig_BatchSize`, darn row

**Findings** (all coverage gaps, class `design`)

- **F1, MEDIUM**, `internal/landingshed/finalize_batch.go` `leadBatch` (the `chain.Conflicted` / `chain.Held` loop and `len(chain.Commits) < 2`). No batch row has two runs whose work conflicts, or a member whose work the chain already holds. Dropping `SetOutcome(slug, OutcomeConflict, "")` or the `leftOut` marks fails no test. Evidence: the diff of `finalize_queue_integration_test.go` uses `OutcomeConflict` only as hand-set setup (lines 368 and 1017 of the file).
- **F2, MEDIUM**, `internal/landingshed/finalize_queue.go` `actOnOutcome`, `case OutcomeConflict`. `AConflictEntryRunsItsSessionUnlockedAndLandsAlone` has no other queued run, and the first `mergeUnlocked` already runs the session unlocked. It therefore still passes if `conflict` returns `queueLead`. "A conflict run leads no batch" (D8) is unpinned; it needs a waiting member that stays unlanded.
- **F3, MEDIUM**, `internal/landingshed/finalize.go:350` (`for ; ; front = true`). The diff deletes `TestFinalize_QueuesAtTheFrontAfterALostRace`, the only test of the loop's front re-queue within one Call. The surviving rows are the resumed-after-fixer row (`finalize_gate_test.go:590`, which uses `returningFromFixer`) and the guard-level row in `parentguard_test.go`. Removing `front = true` fails nothing, though D8 requires a conflict run to retake at the front.
- **F4, MEDIUM**, `internal/landingshed/finalize_queue.go` `joinQueue` (`trueMerge || mode == beamsetting.PullRequestMergeIn`). No test in loomcli or landingshed mentions `PullRequestMergeIn`. Dropping the clause would batch-squash a merge-in task's history.
- **F5, MEDIUM**, `internal/landingshed/finalize_batch.go` `gateChainCommit` and `landPrefix`. Two safety stops have no batch row:
  - A failed `Detach.Restore` must end Stuck naming the dirty paths and `lym loom resume`, with the marker kept. A grep for "could not be put back" in `*_test.go` finds nothing.
  - `ownerChecks` and `recheckLock` before the move (D6): a lock released or an owner changed during the batch gate must move nothing. Deleting either call fails no test.
- **F6, MEDIUM**, `internal/landingshed/finalize_batch.go` `judgeMember`. Every pull-request row is caught by `needsGitHubOnDisk`, so the `resolveWithParentRule` branch (`!decision.Open && decision.Halt == ""`) is unpinned, although D10 requires the resolver per member. No row either shows that a failed judging read leaves the member out rather than in.
- **F7, LOW**, `internal/landingshed/finalize_batch.go` `landPrefix`, mark records. The only records assertion on a leader-built mark expects the fallback `entry.RecordsHead`. Always using the fallback would pass; no batch row has records that moved after join and asserts `RecordsToHold`'s pick (D6).
- **F8, LOW**, `internal/landingshed/finalize.go:640` (the in-loop `mergeNeedsSession`). No row has a `failed` or `conflict` run whose merge under the lock needs a session; the lead-block precheck covers only runs with no outcome. Deleting the block would run a conflict session under the lock with every test green.
- **F9, LOW**, `internal/fabricengine/pusherreads.go` `readLocalBranch` and the two `UpstreamLacks` fills (`internal/fabriccli/anchordeps.go`, `internal/loomcli/landingdeps.go`). These have no row:
  - a marked worktree whose upstream is unset or pruned;
  - a backstop over a pruned tracking ref, which must write nothing;
  - the loomcli `WriteLanding` no-op under `pushSkipped` with a standing mark;
  - `NewestLandingOf` ignoring a trailer reachable only through a second parent.
- **F10, LOW**, `internal/landingshed/finalize_batch.go` `failAsCulprit` and `bisectBatch`. These have no row:
  - a culprit leader whose fixer change is let through and then lands;
  - a spent-attempts culprit (`endSpent`);
  - a runner crash or memory stop at a bisection step rather than on the whole chain.

Tool calls:
1. Grep of landingshed and loomcli tests for front-queue assertions, `PullRequestMergeIn`, `OutcomeConflict` and the restore-failure text: test bodies outside the diff were not in context, and absence needed a search.
2. Read of `finalize_gate_test.go:590-650` and `parentguard_test.go:80-170`: surviving front-of-queue tests were not in context.
