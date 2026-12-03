# Account show takes blocked-until from the current refusal

`lym claude account show` printed each account's "blocked until" time from the usage record's stored `BlockedUntil`, whenever that field was set.
A usage-limit block from the day before therefore showed beside a live five-hour refusal, as in
"admits no session: five_hour forecasts 99.5% with the session, over the target of 95%, blocked until 2026-12-02T17:00:00Z",
while the five-hour window reset at 2026-12-03T12:30:00Z.

The time now comes from the refusal the line prints:

- a usage limit that still holds gives its block's end;
- a five-hour forecast over the target gives the five-hour window's reset;
- a seven-day window at its limit gives the seven-day reset;
- an account that admits a session, or one held back only by the cap on sessions of an unrated account, shows `none`, since no reset ends that cap.

## Design decisions

- `accountForecast.refusalUntil` returns the reason and its end together, and `refusal` wraps it.
  The end and the reason come from one walk of the checks, so they cannot disagree on which check refused.
- The stored `BlockedUntil` is untouched: it still blocks the account while it lies ahead, and the pick order and overview read it as before.
  Only the report's derived time changed.

## Tests

`TestClaude_ShowAccounts` gains two rows, each seeding a block that ended a day earlier:
one with a five-hour window over the target, expecting that window's reset,
and one with a seven-day window at its limit, expecting the seven-day reset.
On the previous code both print the passed block's time.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
