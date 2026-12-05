# farmserve TestUpdate active-run case fails now and then in a landing gate

`farmserve-update-grant-flake` · Note · bug, farm

## Seen (board tidy 20261205T162940Z)

`TestUpdate/ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen` (tier2, `internal/farmserve`) failed in the landing gate of `farm-rootmode-uidmap-refused` (`b2c5896f0`), and the landing went through on a rerun.

## Idea

Find what the case races with and make it hold, or say why it cannot.