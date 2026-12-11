# Gate fix reply

## Fixed

- `internal/loomcli.TestWire_DefaultConfig/webster_deps_are_fully_populated` (`internal/loomcli/wiring_test.go`):
  `11c7d1205` added the func field `Geometry.CodeRunConfinement`, and `reflect.DeepEqual` never reports non-nil funcs equal.
  The test now checks the reader is present in both geometries and clears it before comparing, as it does for `GateConfig`.
  No product code changed.
  The commit carries a `Loosened-Check` line for the field leaving the equality.

`lym gate test --gate darn-write` passed afterwards (tier1 and the guard tier0 run, 0 failed).
One tier1 test was skipped because `node` is not on PATH.

## Left

Nothing.
