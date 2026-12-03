# account show: print the end of the current refusal as blocked until

`lym claude account show` printed the stored end of the last usage-limit block as the account's "blocked until" time.
A block that had passed stayed on the line beside a refusal with another cause.
An account refused for a five-hour forecast of 99.5% showed `blocked until 2026-12-02T17:00:00Z`, a day old,
while its five-hour window resets at 2026-12-03T12:30:00Z, about an hour after the call.

The time is now derived from the refusal that holds at the moment of the call.

## Changes

- `accountForecast.refusalUntil` in `internal/shuttleengine/claudeengine/forecast.go` returns the reason and end time of the first check that refuses.
  `refusal` now calls it and keeps its signature, so the admission checks that use it behave as before.
- The time belongs to the refusal the line names, the first check that refuses, in this order:
  - a usage limit's `BlockedUntil`, while that block holds;
  - the reset of the five-hour window, when its forecast over the target refuses;
  - the reset of the seven-day window, when the week is spent;
  - none, when nothing refuses, when the fallback cap refuses, or when the refusing five-hour window has no live reading.
    No known reset ends the named refusal, so none is printed rather than an invented time.
  - A later check may still refuse after that time:
    a live block that ends before the week resets prints the block's end,
    and a spent week under a five-hour refusal prints the five-hour reset, or none when that window has no live reading.
- `ShowAccounts` prints that time in place of `usage.BlockedUntil`.
- The `account show` help, the `ShowAccounts` and package docs and `docs/reference/claude-accounts.md` say the time is the end of the current refusal.
- `TestClaude_ShowAccounts` seeds a block that passed a day ago beside a five-hour refusal and a spent-week refusal.
  It asserts that the line carries the window's reset, not the passed block.

## Design decisions

- A stored block's end is printed only while that block holds; every other time is a window's reset read at the call,
  so a passed block cannot reach the line.
- A refusal with no known reset reports `none`.
  The alternative was to fall back on the stored block, which would bring the stale value back.

## To check by hand

- `docs/reference/claude-accounts.md`: its account-show paragraph describes the time as the end of the current refusal.
  Check that no other passage of the doc still describes a stored block.
- `refusalUntil` in `forecast.go`: a five-hour refusal on a window with no live reading reports no time.
  Check that this is the wanted output where a window's last reading has passed its reset.
- No run of the real `lym claude account show` against live accounts was made.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
