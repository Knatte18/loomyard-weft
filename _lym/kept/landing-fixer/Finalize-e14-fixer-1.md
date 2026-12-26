verdict: fixed

## Parent changes

## Fixes

- `39d625a4af995993871b5e2f5f4bd6ef34562b57`: lists `Landing.WokeRecently` among the seams of `internal/testkit/envkit` whose nil is a documented default, and removes its entry from `intentionallyNil` in `internal/loomcli/wiring_seams_test.go`, which that made stale. This fixes `TestWire_EverySeamFilled`, `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths`. `lym gate test --gate finalize` passed on this content before the commit.
