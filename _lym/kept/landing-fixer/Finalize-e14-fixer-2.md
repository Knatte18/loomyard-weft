verdict: fixed

## Parent changes

## Fixes

- a9649746e — `TestSmokeTentedGitReachesTheHostThroughTheShim` takes its own 30s keep-warm cap in place of the hub's 5s, which bounded each brokered git exchange and was exceeded under the full tier-2 run's load (`TheShimsFigures` in verify-6, `AStageAndACommitLandOnTheOwnBranch` and its index-lock follow-on in verify-5); the test now passes through the tier-2 gate.
