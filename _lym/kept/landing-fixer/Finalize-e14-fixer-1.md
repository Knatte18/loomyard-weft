verdict: fixed

## Parent changes

## Fixes

- `3060f1f59` fills `Landing.GateNarrowingTrusted` in `envkit.LandingDeps`, answering trusted as `GateRunsWhole` answers whole. The task added the seam to `landingshed.Deps` without filling it in the shared test env, so `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths` reported it nil. `lym gate test --tier 2 ./internal/testkit/envkit` now passes 22 of 22.
