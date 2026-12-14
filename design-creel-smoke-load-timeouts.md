# Tented creel smoke tests time out under gate load

`creel-smoke-load-timeouts` · Task · bug, creel, shuttle

Depends on: [`tent-mail-to-own-orch`](design-tent-mail-to-own-orch.md)

## Seen

On Neve, the landing gate of dobby-recurring-tasks (head ba68af938, no creel, shuttle or tent paths changed) failed twice on different `internal/creelcli` smoke subtests:

- `TestSmokeTentedGitReachesTheHostThroughTheShim/AFailingPreCommitHookStopsTheCommit` and `.../APreCommitHooksStageLandsInTheCommit`: the daemon socket gave no answer within its 5 s wait.
- `TestSmokeTentedMergeTaskRunsItsStepsOnTheHost/AMergeNeverMovesTheBranchHeadNames`: shuttle: the join cap passed before the run recorded its result.

Run alone through tier 2, the shim test passes, its first failing subtest taking 4.35 s against the 5 s wait.
These tests run on the local machine because the farm skips them (no Landlock), alongside the rest of tier 2.

## Idea

Give these smoke tests a margin that holds under a loaded tier-2 run, or wait on a readiness signal instead of a fixed time, so a landing gate does not fail on load alone.
