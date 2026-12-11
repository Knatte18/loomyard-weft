verdict: fixed

## Parent changes

## Fixes

- 4d8c7ab0e — adds `WeaverDeps.DriftAmendments` to envkit's nil-legal seams, since its nil reads no amendments by design; this fixes `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths`, and tier 2 of `./internal/testkit/envkit` now passes 22 of 22.
