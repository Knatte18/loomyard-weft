The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/battencli-broad-flow-tests/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/battencli.TestDobby_ReadsEveryRunStateTheHubHoldsOverOneHub/HubSlotsCountsTheOtherDobbiesRuns/ADoneRunHoldingItsDriverLockCounts:
internal/battencli/dobbyflow_integration_test.go:515: HubSlots() error = load the prime's beam.yaml: config file /tmp/lym-1000/r3sp2/TestDobby_ReadsEveryRunStateTheHubHoldsOverOneHub4062266414/001/container/warp-bare-LYMHUB/_bolt/_lym/config/beam.yaml not found; re-run the verb that starts the r...

github.com/Knatte18/loomyard/internal/battencli.TestBeamFlow_GuardForksAndLandingPrerequisitesHoldOverADirtyPrime/RunArmedFromTheBeamForksTheMemberFromItWhileThePrimeIsDirty:
internal/battencli/beamflow_integration_test.go:213: CreateWorktree(armed): resolve the Claude account of the worktree "armed": claudeengine: worktree "armed" runs on auto, but no account the hub's letters map to holds a login on this machine; the hub has no letter whose account number this mach...

github.com/Knatte18/loomyard/internal/battencli.TestTaskPair_ServesEverySeamAndRowThenTearsDownOnAResumedRun/CreateRowIsIdempotent:
internal/battencli/pairflow_integration_test.go:531: Outcome = "stuck"; want "done" -- an already-present worktree satisfies the row
internal/battencli/pairflow_integration_test.go:534: Next = "Worktree-Create"; want "Seed-Child" -- the run must advance rather than halt

github.com/Knatte18/loomyard/internal/battencli.TestBeamFlow_GuardForksAndLandingPrerequisitesHoldOverADirtyPrime/BeamProjectForksFromItsParentBeamUnmarked:
internal/battencli/beamflow_integration_test.go:246: CreateWorktree(inner): resolve the Claude account of the worktree "inner": claudeengine: worktree "inner" runs on auto, but no account the hub's letters map to holds a login on this machine; the hub has no letter whose account number this mach...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
