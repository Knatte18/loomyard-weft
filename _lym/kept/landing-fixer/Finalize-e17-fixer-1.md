verdict: fixed

## Parent changes

## Fixes

- bca1ae959 — `lym area deploy` had the optional flags `[--since <commit> | --drop]` in its Use line, which `TestCLIForm_EveryCommand` rejects because only required flags may appear there. The Use line is now `deploy`, and both flags stay in the flag list and the Long text.
- d91b4835e — The new `Land.RecordAreaDeploy` seam was nil in `envkit.FullEnv`, which failed `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths`. It was also missing from loomcli's intentionally-nil list, which failed `TestWire_EverySeamFilled`. FullEnv now fills it with a stub, and wire lists it as a batten-only seam that battencli fills. Tier 2 on ./cmd/lym, ./internal/testkit/envkit, ./internal/loomcli and ./internal/areacli: 2919 passed, 0 failed.
