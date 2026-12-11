verdict: fixed

## Parent changes

## Fixes

- de5ae02bf — `TestGate_ARefusedTenterStartRunsNothing` and `TestSandboxNew_DeploysInsideTenter` failed because the new revival and code-run check starts resolved lym's install directory through `selfexec.LymBinary`, which refuses a go test binary. `tentGuards` now takes the directory from the tenter path. In production that path is the running lym binary, through `tenting.Look`; under test it is the stand-in. The `lymBinary` seam no longer returns an error. Both tests pass at tier 2, and `internal/shuttleengine` passes at tier 0.
