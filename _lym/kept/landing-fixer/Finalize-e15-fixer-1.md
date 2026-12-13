verdict: fixed

## Parent changes

## Fixes

- c84554663 envkit: fill the autorun approval seam in the landing fixture — `LandingDeps` now fills `Landing.AutorunApproval` with a stub that reports no approval, so `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths` no longer see it nil.
- a6b2b4f16 battencli: list the autorun approval seam as loom-only — `TestWire_EverySeamFilled`'s intentionally-nil table now lists `Landing.AutorunApproval` with the reason shared by the other landing seams: batten lands no branch.
