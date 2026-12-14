verdict: fixed

## Parent changes

## Fixes

No commit: the failures need no change on the task branch, as ly:orch decided in creel #8083 (option a).
Two landing runs on the same head `ba68af938` failed on different subtests of `internal/creelcli`, each a wait that ran out under gate load:
`TestSmokeTentedGitReachesTheHostThroughTheShim/AFailingPreCommitHookStopsTheCommit` (verify-6) and `.../APreCommitHooksStageLandsInTheCommit` (verify-7) got no answer from the creel daemon's socket within its 5s wait;
`TestSmokeTentedMergeTaskRunsItsStepsOnTheHost/AMergeNeverMovesTheBranchHeadNames` (verify-7) failed with "the join cap passed before the run recorded its result".
The task branch changes no file under creel, the broker, the git shim, tenting or shuttle; its diff from `d9c0253a0` touches the board, beam, dobby and stopclass packages only.
Rerun alone through tier 2 on `ba68af938`, the shim test passed, its first failing subtest in 4.35s against the 5s wait.
The orch files the creel smoke tests' timeout margin under load as its own note; widening those waits stays off this branch.
