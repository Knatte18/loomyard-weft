verdict: fixed

## Parent changes

## Fixes

- `25837c462` fills `LandedOnOrigin` and `PushLanded` in `envkit.FullEnv`'s `Land` seams; their nil values failed `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths`, which now pass in tier 2.
