verdict: fixed

## Parent changes

## Fixes

- 2d828b7aa — fixes `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths` in `internal/testkit/envkit`: the task added `ParentLockDeps.Sleep`, whose nil waits on the real timer, and the kit neither filled it nor listed it as nil-legal. `FullEnv` now fills `Landing.Lock.Sleep` with an instant sleep and the nil-legal list holds it; the package passes at tier2, 22 of 22.
