All listed failures are fixed in one commit, `fix: update reedengine tests for the fourth status line and the autonomy button ranges`.
Each was a test still expecting the three-line bar or the single `autonomy` click range; no product code changed.

- `TestAttachArgv_PreflightOnAKnownGoodSession`: the expected `set-option` count rises by one, for `status-format[3]`.
- `TestPinGeometryOptionsLocked/OneOptionFailureDoesNotStopTheRest/Pair` and `/PrimeMark`: same count change.
- `TestPinGeometryOptionsLocked/FailedHookPinIsNonFatal`: same count change.
- `TestBindingArgvs_.../the_status_click_dispatches_on_every_range_type`: now asserts the `#{m:autonomy-*,#{mouse_status_range}}` dispatch instead of the exact `autonomy` range.

`lym gate test --gate darn-write` passes with no failures.
