verdict: fixed

## Parent changes

## Fixes

- `25837c462` fills `LandedOnOrigin` and `PushLanded` in `envkit.FullEnv`'s `Land` seams; their nil values failed `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths`, which now pass in tier 2.
- `9b6e916b2` lists `Land.LandedOnOrigin` and `Land.PushLanded` in `TestWire_EverySeamFilled`'s batten-only seams, which `battencli` fills and `wire` leaves nil like every other `Land` seam; the test now passes in tier 2.
