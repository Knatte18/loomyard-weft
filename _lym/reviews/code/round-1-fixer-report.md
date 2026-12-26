---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The approval check is as proposed. The acceptance drop is not: comparing the checks of commit.Body and origin.Body would also drop an acceptance origin made under a changed check whenever an unrelated local commit, such as a retitle, still carried the old body. Each acceptance is instead compared with the check in the body it was made against (origin's or the commit's) against the merged body."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: `changeEntry` calls `checkReplayedApproval` and `dropStaleAcceptances`, both in `goalapproval.go`; `keepGoalFacts` uses the same drop.
- F1, forced by the file-length cap: `applyDesignFile` and `sameFile` moved from `replay.go` to the new `replayfiles.go`.
- F2: `bodySection` reads no heading inside a fenced code block.
- F3, F4, F5: `StartRefusal` and `countGoalRun` cover every approved project above a task, done or not, and pass a started run by.
- F6: `ReleaseWrite` opens the release of a `feature` task under an approved goal.
  The unverified fact holds: `goal` in `internal/boardcli/goal.go` is restricted only in the help's audience listing,
  and the triage stencil says read-only commands are always open.
- F7, F9: the goal spec says where an operator's change is also recorded, and names the front-task exemption.
- F8: `firstPassExited` posts no refused start for a task the board reads as held by a reached budget.
- F10, F11, F12, F13: text corrections.

Commits: one per group of findings, then one for the self-check.

Red-checks, each run through `lym gate test --tier tier0` against broken code, then restored with `git diff` empty:

- `TestParseGoal/AFencedCommentIsNoHeading`: with fences ignored, the goal text stopped at the comment.
- `TestClaimRunStart_CountsOnTheBudgetOfTheApprovedGoal`:
  with the run-status pass removed, a started task read as refused;
  with only the nearest project walked and counted, both nested-goal rows claimed the start they should refuse;
  with done projects left out, `ADoneProjectStillHoldsItsTasks` claimed the start.
- `TestFabricReplay`: with the approval check removed, both refusal rows applied the change;
  with every acceptance compared against the commit's body, `AnAcceptanceOriginMadeStaysUnderAnUnrelatedChange` lost it;
  with every acceptance compared against the merged body, `AnAcceptanceReplayedOntoAChangedCheckIsDropped` kept it.
- `TestStartReady_ReachedBudget`: with the budget case disabled, the pass was recorded and noticed as a refused start.
- `TestDobbyTasks_ReadsDependenciesAndParent`: with the holding project not recorded, the done project carried no reached limit.

## Self-check

- fix-code-correctness 1, MEDIUM (nobody is told of a done project's held budget): fixed;
  `DobbyTasks` gives a done project its reached limits while its budget holds a released task,
  and the user note's closing sentence follows.
- fix-code-consistency 1, MEDIUM: same finding, fixed as above.
- fix-code-consistency 2, MEDIUM (`ClaimRunStart` docstring): fixed.
- fix-code-consistency 3, LOW (`lym board goal` prints no reached limit for a done project):
  fixed differently; the project's `reached` now lists them, through the exported `UsedUpLimits`.
  Asking by task still answers that it stands under no approved goal:
  the approval does end with the project, and the triage release rule reads that answer.
- fix-code-consistency 4, LOW (`feature` sentence in the board package doc): fixed.
- fix-code-consistency 5, LOW (texts naming the task's own goal): fixed.
- fix-code-consistency 6, LOW (spec on when the approval ends): fixed.
- fix-proposal 1, MEDIUM: same as fix-code-consistency 3.
- fix-proposal 2, MEDIUM: same as fix-code-correctness 1.
- fix-proposal 3, LOW: same as fix-code-consistency 6.

## Disputed

## Deferred

## Handed to the parent

## Rulings
