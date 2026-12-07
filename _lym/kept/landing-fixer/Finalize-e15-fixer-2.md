verdict: fixed

## Parent changes

## Fixes

- 2d828b7aa — fixes `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths` in `internal/testkit/envkit`: the task added `ParentLockDeps.Sleep`, whose nil waits on the real timer, and the kit neither filled it nor listed it as nil-legal. `FullEnv` now fills `Landing.Lock.Sleep` with an instant sleep and the nil-legal list holds it.
- 2bf8b4c92 — fixes `TestWire_EverySeamFilled` in `internal/loomcli`: with `Landing.Lock.Sleep` nil-legal, the nil-seam check no longer reports it, so its entry in the wire check's `intentionallyNil` list failed as stale and is removed. The wire and nil-seam tests pass at tier2.
