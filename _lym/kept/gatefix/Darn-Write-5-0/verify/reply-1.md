# Gate fix reply

Cause: commit `43e40c6ef` added one `set-option` call per geometry pin run (`@lym_farm_click_command`),
and the expected call counts in `internal/reedengine` were not raised.
Product code is unchanged.

## Fixed

- `TestAttachArgv_PreflightOnAKnownGoodSession`: expected count 22 to 23 (plus the shell pins), with its comment naming the farm pin.
- `TestPinGeometryOptionsLocked/OneOptionFailureDoesNotStopTheRest/Pair`: 16 to 17.
- `TestPinGeometryOptionsLocked/OneOptionFailureDoesNotStopTheRest/PrimeMark`: 17 to 18.
- `TestPinGeometryOptionsLocked/FailedHookPinIsNonFatal`: 16 to 17.

The assertions stay exact, so no check is loosened.
`lym gate test --gate darn-write` passes after the commit, with no failures.

## Left

Nothing.
