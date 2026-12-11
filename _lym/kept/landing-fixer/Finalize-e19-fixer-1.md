verdict: fixed

## Parent changes

## Fixes

- e22afc4f0 fixes `internal/battencli` `TestWire_EverySeamFilled`: the task added the `shedrecipe.Env.FormatStep` seam, which batten's `wire` leaves nil. The fix lists it in `intentionallyNil`, because batten runs no verify gate and no build row, and its `VerifyMergeBase` is nil, so a format step wired there would never run. The test now passes in tier 2.
