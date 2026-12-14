verdict: fixed

## Parent changes

## Fixes

No commit: the failure needs no change on the task branch.
`TestSmokeTentedGitReachesTheHostThroughTheShim/AFailingPreCommitHookStopsTheCommit` failed in the landing run when the tented `git add stopped.txt` got no answer from the creel daemon's socket within its 5s wait (subtest 5.26s).
The task branch changes no file under `internal/creelcli`, the broker, the git shim or tenting; its diff from `d9c0253a0` touches the board, beam, dobby and stopclass packages only.
Rerun alone with `lym gate test --tier 2 ./internal/creelcli -- -run TestSmokeTentedGitReachesTheHostThroughTheShim` on `ba68af938`, the whole test passed, that subtest in 4.35s.
The subtest runs close to the daemon's 5s socket wait, so it timed out under the full gate's load; that margin is a pre-existing property of main's creel broker, not of this task.
