verdict: fixed

## Parent changes

## Fixes

- 97e7a9b2e — lists `WebsterDeps.MergeParent` and `WeaverDeps.MergeParent` as nil-legal in `internal/testkit/envkit`; both fields document nil as merging nothing, and the Webster and Weaver entries fill them from `Env.Landing`. This fixes `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths` in envkit, and `TestWire_EverySeamFilled` in battencli, which skips envkit's nil-legal paths; tier 2 of both packages now passes: 1250 passed, 0 failed.
