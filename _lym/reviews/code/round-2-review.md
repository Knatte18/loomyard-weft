---
verdict: APPROVED
findings:
  - id: F1
    carries: F7
    severity: MEDIUM
    class: decision
    location: _lym/landing/summary.md
    summary: The board entry's targets of 15 s at tier1 and 30 s at tier2 are still not met (after-figures 30.9 s and 49.3 s at tier1, 53.2 s and 47.6 s at tier2), and the decision record holds no added entry that accepts the shortfall.
    fix: Leave the code as it stands and defer to the run's parent. The parent either accepts the measured figures as the task's result, or files the remaining tier1 and tier2 speed work as a board note for a new task.
  - id: F2
    carries: F8
    severity: MEDIUM
    class: consistency
    location: internal/loomcli/finalize_queue_bisect_test.go#TestFinalizeQueue_BisectsAFailedBatch
    summary: "Four loosened checks still carry a Loosened-Check trailer with no measured cause: the budget-only bisection prefix and the first-gate memory-pressure stop (c6838c6ac, each needed a hub of its own), the PushNow check of TestLocalLanding_FlowOverOneHub (682296043) and the reed-session check of TestLoomResumeReconcilesThenRefusesWithoutLiveDriver (e004b2495). The change description also says judgeBatchGate and stepAfterBisection rows pin the first two, but neither reaches bisectBatch's batchGateBudgetOnly case (internal/landingshed/finalize_batch.go:522) or leadBatch's batchGateUnjudged halt (finalize_batch.go:469-470); no test in the range drives either branch."
    fix: "Two choices; the measured figure needs a run of the old tests at their pre-change commits, which no fixer can make. (a) Restore the checks live. In TestFinalizeQueue_BisectsAFailedBatch (internal/loomcli/finalize_queue_bisect_test.go) add two phases after q.clearQueue(), each on fresh slugs through q.addWorked and q.join, rebuilt from the base subtests ABudgetOnlyBisectionPrefixGivesUpTheBatchWithNoFailedOutcomeOrFixer and AMemoryPressureStopHaltsTheLeaderWithNoBisection (internal/loomcli/finalize_queue_integration_test.go at 86523fd83, lines 2161-2233). The first gates the whole chain with a plain failure and a shorter prefix with only the budget line \"budget findings: example.com/m/slow; other failures: none; way forward: cut the tests\", sets deps.FixerSeats = &spentFixerSeats{}, calls q.requireDone, and asserts 3 recorded gate runs, 0 fixer runs, the leader's file alone on the parent and empty outcomes for the members. The second cats a file holding gateslot.MemoryPressureLine(\"tier1 (exit 1)\") on every run, calls q.requireLandingStop, and asserts 1 recorded gate run and empty outcomes. Then change the sentence of _lym/landing/summary.md that says the budget-only bisection and the first-gate memory-pressure stop are pinned by judgeBatchGate and stepAfterBisection rows to say they are driven live. For the PushNow check, move the PushNow assertion of internal/loomcli/landlocally_integration_test.go:329 to the first step whose landing sets the landing key's PushNow; unverified: which earlier step that is, since AFirstLandingWithoutSquashIsATrailerMergeAndPushesNothing was not read in full. The resume check stays loosened unless the test moves back to tier2. Unverified: that each restored phase fails once its branch in finalize_batch.go is broken. (b) Accept the gap: leave the tests as they are and defer to the run's parent, who rules on the four loosened checks without a measured cause."
prior:
  - id: F1
    status: resolved
    answer: internal/loomcore/disagreeingseed_test.go is gone; the live step of TestLoomVerbsOverABadReedPair still reaches the refusal.
  - id: F2
    status: resolved
    answer: The phase ABatchLeavesOutEveryMemberThatCannotLandAndLandsTheStandingOnesUpToItsSize of TestFinalizeQueue_LandsABatch drives the leave-out causes live.
  - id: F3
    status: resolved
    answer: The phase ALeaderHoldingAFixerChangeLeadsNoBatchAndItsEntryFailsBeforeTheFixReview asserts the leader's failed outcome, the waiter's empty one and neither landed.
  - id: F4
    status: resolved
    answer: The phase AMemoryPressureStopMidBisectionHaltsTheLeaderBeforeAnyRunLands asserts the landing stop, two gate runs and empty outcomes for all three runs, as the base subtest did.
  - id: F5
    status: resolved
    answer: The step ALandingCommitRemovedFromTheParentIsNotPushedUntilItIsMergedAgain reaches the Carries read live; the fixer's placement reason holds.
  - id: F6
    status: resolved
    answer: replacedDecisionRecord breaks after the newest commit naming the record, so only that commit pays RecordsCommitIsAfter and an older commit's check cannot fail the read.
  - id: F7
    status: open
  - id: F8
    status: open
  - id: F9
    status: resolved
    answer: The scenario row with flowRecordSeedArrasSlug runs runReseededArrasResume in TestSmokeProviderlessHubFlows.
  - id: F10
    status: resolved
    answer: runLLMSeededStart runs the subtest shed step adds no status strand.
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
    answer: The kept row of TestReceiverWorktrees, a project record with no member pairs, is a case the tier1 beam test does not reach.
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
---

### [MEDIUM] The tier1 and tier2 targets are not met and no parent ruling accepts it

**Location:** `_lym/landing/summary.md`

**Issue:** Carried from round 1's F7.
The board entry sets 15 s at tier1 and 30 s at tier2.
The change description's after-figures are 30.9 s and 49.3 s at tier1 and 53.2 s and 47.6 s at tier2, measured before four phases were driven live again.
The decision record holds no added entry since round 1, so the held finding stays open for the parent.

### [MEDIUM] Four loosened checks still carry no measured cause, and two are claimed pinned by rows that do not reach them

**Location:** `internal/loomcli/finalize_queue_bisect_test.go#TestFinalizeQueue_BisectsAFailedBatch`

**Issue:** Carried from round 1's F8, whose fix was applied only to the fast-forward-conflict check.
The trailers of c6838c6ac, 682296043 and e004b2495 still give a structural reason rather than a measurement.
The c6838c6ac trailer and the change description say `judgeBatchGate` and `stepAfterBisection` rows pin the budget-only bisection prefix and the first-gate memory-pressure stop.
`judgeBatchGate` pins only the verdict, and `stepAfterBisection` takes `givenUp` as input.
Neither pins the `case batchGateBudgetOnly: return nil, true` mapping in `bisectBatch` or the `case batchGateUnjudged` halt in `leadBatch`'s first gate, and no test in the range drives either branch.
A change that routed a budget-only prefix to blame would give a run a failed outcome and send it to its fixer, and nothing would catch it.

## Rejected

- Focus 1, loom refusals pinned one by one: `internal/loomcore/storedrecord_test.go#TestStoredRecordStartRefusal` gives its own row and exact message to the board-open, record-read, status-probe and recipe-judge refusals.
  The live flow `TestLoomVerbsOverABadReedPair` already reaches the no-record and unreadable-board refusals.
  This conflicts with PATTERN-refusal-way-forward's row-of-its-own rule.
  The file is not in this round's changes file and the rows were not touched by round 1's fixes, so the incremental round's rule bars raising it now; the parent may file it as a board note.
  No test under `internal/loomcli` added or changed in the fix commits pins a single loom refusal on its own.
- Focus 3: `replacedDecisionRecord` runs the git check only for the newest replace commit that names the record, and breaks there, so an older commit's failed check cannot fail the read. Not a defect.
- `internal/runpusher/parent.go`: `settleLandingOwedElsewhere` and `dropLanding` are now one-call helpers that no test calls, since F15 deleted their per-helper test. This is a LOW cleanup, outside what an incremental round raises.
- `internal/loomcli/projectrecord.go#decisionReceivers` and `internal/loomcli/landingdeps.go#oldestHeldRecords`: their doc comments now name `loomcore.ReceiverWorktrees` and `loomcore.OldestHeldRecords` in place of the behaviour they used to state, which `docs/code-comment-conventions.md` forbids. Neither file is in the changes file, and the issue is not BLOCKING.

## Focus departures

- "Tests the range deletes from internal/loomcli (finalize queue, parent push, record-seed resume, driving surface) and internal/runpusher: for each deleted behaviour, does a remaining test at any tier still reach the production read it exercised" — I listed every test and subtest name the range removes and matched the parent-push, finalize-queue, landing-deps and round-1 restored cases to their new steps and phases.
  I did not trace each of the deleted driving-surface and smoke subtests to the production read it exercised, so the answer for those is unverified.
  The trailer half of the directive is answered in the carried F8 finding.
