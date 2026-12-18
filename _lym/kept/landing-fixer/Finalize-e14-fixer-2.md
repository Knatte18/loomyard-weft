verdict: fixed

## Parent changes

## Fixes

- 7174751ad fixes the race in `TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds` (`internal/viewcli`). `runproc.List` leaves out an exited child the server has not reaped yet, so the test read the outcome state before the server wrote the refused child's outcome and found the earlier successful `farm` outcome. The test now polls the state until a `farm` outcome ended after the held-lock post, then asserts its refusal as before. It passed on the tier-2 farm host.
