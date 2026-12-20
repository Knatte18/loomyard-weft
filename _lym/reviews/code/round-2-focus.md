---
round: 2
focus:
  - "cmd/lym/farmjob.go gateJobs.Run, lymnet/farmwire (RunResult.Written, MaxWrittenNamed, MaxFrameBytes) and sendRunEnd in lymnet/farmserve/connection.go: can any set of written names make the result too large for its frame, so that the farm verdict is lost?"
  - "internal/gatecli/farmresults.go copyBack: for every path a farm can name, including anything under or equal to .git and a non-regular file such as a FIFO or a symlink, what does the caller's worktree get written or read, and can the call block?"
  - "internal/gatecli/farmresults.go copyBack and copyBackWritten, and internal/gaterun/attempt.go and strayfiles.go: which writes of a farm run in its tree (ignored paths, deletions, mode-only changes, non-regular entries, a failed post-run listing) are neither carried back nor named, and does the change state each such bound where a caller can learn it?"
  - "internal/gatecli/farmresults_test.go and lymnet/farmserve/results_test.go: is there a test that fails if the dropped-files line, the unnamed count, its place among the causes, the unchanged outcome, or the farm-side refusals of writtenFileChunks break?"
  - "internal/gatecli/tierrun.go runTierChecked: can a farm run that already carries a stray-files line get a second, different one in stderr and in the causes?"
  - "_lym/landing/summary.md and docs/gate-farm.md: do the list of tests not run (the changed tier1 tests TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle and TestFarmWorktreeFlowsOnOneLiveFarm), the merge-danger door given the ProtocolVersion 18 wire change, and the operator-facing account of copy-back agree with the diff?"
---
