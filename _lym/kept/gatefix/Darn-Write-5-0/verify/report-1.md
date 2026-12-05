The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/old-layout-hub-way-forward/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/fabricengine.TestRemoteRefsLock_FabricengineFetchesWritingTrackingRefsGoThroughGitrepo:
internal/fabricengine/remoterefslock_test.go:71: `PATTERN-gitrepo-client-boundary` violated: internal/fabricengine/clone.go:742 uses FetchUnderHeldRemoteRefs, which takes no remote-refs lock; use gitrepo's FetchWithArgs, which takes the remote-refs lock

github.com/Knatte18/loomyard/internal/fabricengine.TestEngineTests_StayWithinTheBuilderCallCap:
internal/fabricengine/builderbudget_test.go:141: internal/fabricengine's tests make 70 fixture builder calls, over the cap of 64; heaviest files: internal/fabricengine/broadmerge_test.go (32), internal/fabricengine/broadrig_test.go (16), internal/fabricengine/broadreconcile_test.go (12), interna...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
