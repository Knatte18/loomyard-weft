verdict: fixed

## Parent changes

## Fixes

No commit: the landing gate failed with no failing test.
Its log shows tier2 sent to host farm and refused, since the farm on septim runs lym build 78a670ff7418 and this hub runs 8595ce832a1f.
`lym gate test --gate finalize --host local` on this tree passes: tier2 46279 passed, 0 failed; tier4 1 passed, 0 failed.
The re-check passes once it runs on this machine or once the farm runs the hub's build.
