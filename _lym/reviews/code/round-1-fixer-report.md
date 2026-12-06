---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed last step would run over the ledger the earlier steps leave: a standing landing of a done run whose commit is on the parent past origin, which a pass pushes, so the step's origin-tip assertion could not hold. The step sits after the second step, where the branch is level with origin, and ends by merging the removed commit again, pushing and settling, so no refusal or owed landing stands for the steps after it."
  - id: F6
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "Dropped part: Loosened-Check trailers with a measured cause for the resume check (e004b2495), the PushNow check (682296043), the budget-only bisection prefix and the first-gate memory-pressure stop (c6838c6ac). No gate log or the remeasure report holds a per-test time for those own-hub cases; the figure needs a run of the old tests at their pre-change commits, which a fixer cannot make. The checks F2 to F5 name are restored, and one empty commit gives the fast-forward-conflict check its measured 0.67 s."
  - id: F9
    disposition: fixed-differently
    reason: "Instead of a copy of runRecordSeedResume, both record-seed scenarios call one helper, recordSeedWayForward.follow, so the two ways forward share their steps. The scenario row, pair slug and registration are as proposed."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "TestReceiverWorktrees keeps its row AProjectRecordWithNoMemberPairsReachesTheBeamAlone as a direct test, since TestBeamHub_DecisionSeamsAndTheProjectRecordCommit builds a beam with member pairs and never reaches it. The other two rows and the first row of TestMemberPairNames are deleted as proposed."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed-differently
    reason: "TestPeersVerb reaches no board status that is no run status and no recipe with no rows, since the verb filters to run-status tasks and its rows are never empty. TestProducerRow keeps the rows AStatusThatIsNoRunStatusIsZero and ARecipeWithNoRowsIsZero; the three rows the verb already reaches are deleted."
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

# Fixer report, code review round 1

`F7` is a `decision`-class finding held by the parent, so this report leaves it out.
Gate runs went to the farm host `septim` for tier1 and tier2, and to the local host for tier0.

## What changed

Each commit is named by its finding ids.

- **F1** deletes `internal/loomcore/disagreeingseed_test.go`.
  The code that maps the refusal to the `unseeded` kind is the seed stage in `internal/loomcli/step.go`, not the sentinel wrap, so the live step keeps asserting the kind, the `rm` and the re-seed way forward.
  A Loosened-Check trailer names the exact wording and the wrap.
- **F2, F3, F19** add two phases and a helper to `finalize_queue_batch_test.go`:
  - `ALeaderHoldingAFixerChangeLeadsNoBatchAndItsEntryFailsBeforeTheFixReview` in `TestFinalizeQueue_BatchMeetsAMovingParent`, before the rebuild phase.
  - `ABatchLeavesOutEveryMemberThatCannotLandAndLandsTheStandingOnesUpToItsSize` in `TestFinalizeQueue_LandsABatch`, with `amendMember` re-added.
    It plants a live pause record, a dead owner process, a head moved after the batch was taken, a branch behind origin, a foreign parent owner,
    an unreadable `beam.pull_request`, a missing pair directory, an ended entry, a beam owned on origin alone and a pawl beam with a child pair.
    The batch size is `1 + standing + pairs + beams`, derived from the lists, and the last member joined is left in the queue.
  - `_lym/landing/summary.md`, which the repository's own history does not track, now says the leave-out batch is one phase on the flow's shared hub.
    It also names the first-gate memory-pressure stop as the one still pinned by rows, sets `**Blast radius:** loom`, and notes the times were not measured again.
    `lym loom validate-description` answers `ok: true`.
- **F4** adds `AMemoryPressureStopMidBisectionHaltsTheLeaderBeforeAnyRunLands` as the last phase of `TestFinalizeQueue_BisectsAFailedBatch`.
- **F5, F13** add the step `ALandingCommitRemovedFromTheParentIsNotPushedUntilItIsMergedAgain` to `TestParentPush_PlainRunsOnThePrime`, and rename `leftOutMemberSlugs` to `plainPushRunSlugs`.
  `runsHubStartStates` keeps the three states the callers copy.
- **F6** makes `replacedDecisionRecord` stop at the newest commit that names the record, so only that one pays the git check.
- **F9, F12** add the pair `flow-record-seed-arras`, its scenario row and `runReseededArrasResume` to the tier2 hub flow, and name `TestLoomVerbsOverABadReedPair` in the two comments.
- **F10** adds the `shed step adds no status strand` subtest to `runLLMSeededStart`.
- **F11** adds the `internal/loomcore` section to `pattern/PATTERN-leaf-packages.md`.
- **F14** deletes the first row of `TestMemberPairNames` and reduces `TestReceiverWorktrees` to the no-member-pairs case.
- **F15, F18** delete the two narrow `runpusher` tests and the unused `reflect` import, and take the owner wording of two `TestDecideParentPush` rows from literals.
  A Loosened-Check trailer names the exact refusal text.
- **F16** reduces `TestProducerRow` to the two rows the peers verb never reaches.
- **F17** deletes the live refusal row of `TestAheadAwait_OverRealHub`.
- **F8** records one empty commit with a Loosened-Check line for the fast-forward-conflict check (measured 0.67 s), next to the restored checks.
- Two follow-up commits fix the stale comments the self-check found.

## Red-checks

Each break was made in the working tree, run through `lym gate test`, and restored by editing the text back; `git diff` then showed only the intended changes.

- `ALeaderHoldingAFixerChangeLeadsNoBatch...` failed at `finalize_queue_batch_test.go:409` with the failed-outcome write removed from `finalize_queue.go`.
- `AMemoryPressureStopMidBisection...` failed at `finalize_queue_bisect_test.go:217` with the `batchGateUnjudged` halt turned into a passed prefix.
- `ABatchLeavesOutEveryMember...` failed naming `paused` with the pause read forced false in `landingdeps.go`.
  A second run broke the stand and landing reads in `finalize_batch.go`, and it failed naming `ended`, `foreign`, `unjudged`, `moved`, `orphan`, `behind`, `elsewhere`, `blocked` and `late`.
  A third break of the seam-build skip made the `homeless` member panic the test.
- `ALandingCommitRemovedFromTheParentIsNotPushedUntilItIsMergedAgain` failed at `parentpush_integration_test.go:385` with the `Carries` result forced true in `parent.go`.
- `TestSmokeProviderlessHubFlows/record-seed_resume_of_a_re-seeded_arras_run` failed on the resume message with the message changed in `resume.go`.
  The full tier2 flow then passed, 24 of 24.
- `TestDecideParentPush` failed both owner rows with the `ownerBlocker` wording changed, and `TestReceiverWorktrees` failed with the helper returning the beam twice, both at tier0.
- The `shed step adds no status strand` subtest is **not red-checked**: it is a negative guard, and no line in the tree makes the step add a strand, so breaking it would need new code in the step path.
  The subtest ran and passed in the tier2 run.
- The row deletions of F14 and F16 and the test deletions of F1, F15 and F17 add no assertion, so they need no red-check.

## Disputed

None.

## Deferred

No finding is deferred whole.
The dropped part of F8 is the Loosened-Check trailers with a measured cause for the resume check (reed state file read in place of a live session), the `PushNow` check, the budget-only bisection prefix and the first-gate memory-pressure stop.
Each needs the per-test time of the old own-hub case, which only a run of the old tests at their commits before the change gives: `e004b2495~1`, `682296043~1` and `c6838c6ac~1`.
A fixer makes no second checkout, so the parent or a later step takes those figures.

## Rulings

None reached this round.

## Self-check

- fix-code-correctness, LOW: only the pause cause of the leave-out phase was red-checked. **Fixed**, by the second and third break runs listed above, which show the other causes fail the phase when their reads break.
- fix-consistency, LOW: the plain-runs flow's doc comment said every scenario takes the next unused run. **Fixed as proposed.**
- fix-consistency, LOW: the summary said the leave-out hub is gone while the phase builds many pairs, and its times were taken before the added phases. **Fixed as proposed**, by rewording the sentence and noting the times were not measured again.
- fix-consistency, LOW: the bisect flow's header omitted the halting phase. **Fixed as proposed.**
- fix-proposal: no findings.
- fix-affected-set: no findings; it left F14, F16 and F17 unchecked, since their premises are single sites.
- No fork returned without a report.
