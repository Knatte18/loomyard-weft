# Account show prints a stale blocked-until time

`account-blocked-until-stale` · Task · bug, claude · running · Code-Burler-Review

## Seen (2026-12-03 ~11:25 UTC)

`lym claude account show` printed for account B:
"admits no session: five_hour forecasts 99.5% with the session, over the target of 95%, blocked until 2026-12-02T17:00:00Z".
The refusal itself is right, but the "blocked until" time is a day old; the five-hour window resets 2026-12-03T12:30:00Z.

## Idea

The "blocked until" time is derived from the current refusal: the reset of the window that refuses, not a stored value from an earlier block.
