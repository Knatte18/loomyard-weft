---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: TestCapture_AfterTheParentMerge (tier1, driftcli) fast-forwards the pair to an upstream-only tip, leaves the local parent at the fork point, writes the merge record and runs lym drift capture at a running Drift-Baseline. Both the verb (cli.go:182) and the detached capture-child (cli.go:319) read gitFacts and CheckMainCapture, so the test fails if gitFacts ignores the record. It passed in this round's tier1 run.
  - id: F2
    status: resolved
    answer: TestDependencyAwaitEntry covers the unknown and the missing phase and asserts the way forward and both phase values.
  - id: F3
    status: resolved
    answer: Call reads the progress record before Spawn when respawning, and respawnStatusTime takes the later of that and the post-spawn status time. The new subtest writes the record inside the Spawn fake and passes.
  - id: F4
    status: resolved
    answer: The after-plan row clears the mark on an absent record. aheadOfSetter skips a clear for a run with no board entry, which aheadwiring_integration_test.go asserts.
  - id: F5
    status: resolved
    answer: TestAheadCheckGotoGuard_RefusesOnceTheCodeBranchHoldsItsOwnCommit now calls loomCLI.settledGuard(), so dropping the Ahead-Check arm from composeGotoGuards fails it.
  - id: F6
    status: resolved
    answer: BranchPoint logs an unreadable record and returns the merge base. TestBranchPoint has the undecodable row and its doc says so.
  - id: F7
    status: resolved
    answer: The AlignTip closure writes the record anew when it is absent or undecodable. TestDependencyAwaitEntry_WritesTheMergeRecordAnew drives both and settles.
  - id: F8
    status: resolved
    answer: MergeParent checks dirty paths after the pre-merge clear and returns a Stuck naming the paths with a removal way forward. The uncommitted-file row of TestAheadAwait_RefusesAMergeOfTheTasksOwnWork reaches it.
  - id: F9
    status: resolved
    answer: noticeRespawnCapped passes the later of the status and plan-ahead record times to RespawnCapReached. A TestReadNoticeChild row covers a progress write.
  - id: F10
    status: resolved
    answer: The comments on respawns, respawnStatusTime, respawnCap, the memory fields, RespawnCap, RespawnCapReached, Call, InnerRunDeps.ChildProgress and ChildReading.RespawnCap all name the progress record.
  - id: F11
    status: resolved
    answer: TestAheadAwait_OverRealHub has the subtest the goto guard admits Ahead-Check over the merged upstream commits, with the local parent still behind.
  - id: F12
    status: resolved
    answer: A mixed row is added, and the owed row asserts fabricengine.FailedPushWayForward of the recorded failure.
  - id: F13
    status: resolved
    answer: The settle subtest asserts ParentBranch, TaskBase, TaskHead, MergeCommit and UpToDate. TestMergeParent_KeepsTheEarlierAlignedTip covers the kept aligned tip.
  - id: F14
    status: resolved
    answer: TestWire_ChildProgressReadsTheTaskWorktreesPlanAheadRecord covers the absent worktree, the absent record and the record's time.
---

This is an incremental round.
Every prior finding is resolved in code, and none of the changed hunks gives a new BLOCKING defect.
`lym gate test --tier 0 --tier 1` passed over landingshed, shedrecipe, loomshed, battenshed, battencli, driftcli and loomcli.
Tier0 ran 5744 tests and tier1 ran 686, with no failures.
Every test the fixes added ran and passed in its tier.

## Focus entries

- `gitFacts` and `capture-child`: driven by `TestCapture_AfterTheParentMerge`, as F1's answer records. The local parent is asserted to stay at the fork point.
- `dependencyAwaitEntry`: both phase refusals are reached and their way forward asserted. A re-entry after the merged-tip mark, with the merge record absent or undecodable, writes the record anew with the parent branch and both tips, and the row settles.
- `innerRunProducer.Call`: a write before the decision read, or during the spawn, counts. Two windows are absorbed, and neither is a defect. A write between the decision read and the pre-spawn read cannot come from the child, which has no driver at work then. A progress write during the spawn that is followed by a later status write in the same spawn is absorbed, because the two times are folded into one maximum. `Spawn` waits only for the bootstrap (`internal/battenshed/deps.go`), and the row runs after it, so I found no path where the record write comes first. The during-spawn subtest drives the case the focus asks about.
- The respawn-count readers: Run-Shed and the dobby notice both compare the later of the status and progress times with `RespawnStatusTime`. Their comments say so, and the wiring test covers the path and the absent cases.
- Plan-ahead mark clears: the after-plan phase clears on an absent or settled record. Both phases clear on the merge path before the settle. The before-plan phase leaves the mark on `ahead`, a settled record and an absent record, which is what D2 and D3 ask for.
- The `settledGuard` composition: dropping the Ahead-Check arm fails `TestAheadCheckGotoGuard_RefusesOnceTheCodeBranchHoldsItsOwnCommit`. The arm's admission after a merge-in is covered by the `TestAheadAwait_OverRealHub` subtest.
- `BranchPoint` and `MergeParent`: a damaged record reads as absent in both, through `readMergeBefore` and `BranchPoint`. A dirty tree ends Stuck with a removal way forward. The written record's fields are asserted.

## Rejected

- With no plan-ahead record, the after-plan clear now runs `board.SetAheadOf(nil)` for every jacquard run, and that goes through `PullThenCommitWritten`, so it reaches origin. D5 step 1 asks for this clear, and the round-1 F4 fix proposed it. I could not establish that an unreachable origin there is a regression next to the run's other board writes, so no finding.
- The `aheadOfSetter` comment says the local mark is not read, but the function reads the local entry's existence. That is consistent: it reads whether the entry exists, not its mark.
