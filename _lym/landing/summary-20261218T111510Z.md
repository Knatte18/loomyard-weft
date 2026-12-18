# Wait out a usage-limit stall that only an API error shows

When the provider's usage limit ends a turn, Claude Code fires a `StopFailure` hook line and no `Stop`.
The event parser yields no held turn end from that line,
so `Wait` never asked the account switch about the limit and never started its usage-limit wait.
In a run whose spec sets no `APIErrorRetries`, the session read `idle-stalled` with cause `api-error` and stood until the run's deadline.
Nothing typed the resume line at the limit's reset.

The API-error stall bound (`boundAPIErrorStall` in `internal/shuttleengine/apierrorretry.go`) now hands such a stall to the account switch,
as `Wait` already does for a held turn end's limit:

- The usage limit is read once the API-error turn end has stood for the 30-second settle (`apiErrorRetryBackoff`).
  It is read again before the bound re-sends the turn or ends the run.
  Before this change it was read only at the ten-minute bound.
- A limited turn end goes to `switchAccountAtLimit` through the new `takeAPIErrorLimit`.
  The switch relaunches the session under another account, or the run begins its usage-limit wait.
  The wait holds the turn end uncounted until the limit's capped reset and then sends `usageLimitResumeLine` once.
  The run's deadline excludes the wait, as it does for a held turn end.
- The hold shows while the wait lasts.
  The hold's offset is what lets a turn the session takes up during the wait end that wait with no send.
- A re-send the stall bound recorded for the stall is cleared once the switch takes the limit.

## Design decisions

- **Only runs with no `APIErrorRetries` change.**
  A spec that sets re-sends still re-sends a usage-limited API error and hands it on like any other error, as its doc comment states.
  The stall described here is a stall of the no-re-send path.
- **Two limit readings, not one per tick.**
  The transcript entry the reading depends on can land after the hook line.
  So the limit is read once at the settle, and once more when the stall bound is due to act.
  This keeps a late entry from turning a usage-limit stall into an `api-error` end,
  and it avoids reading the transcript every second over the ten-minute bound.
- **No account switch, no change.**
  An engine without `AccountSwitcher`, a failed switch, or a relaunch that never began still leaves the stall standing until the deadline.
  The two existing test rows for that case are renamed to say so.

## Tests

`TestWait_UsageLimitTheSwitchDoesNotTakeIsWaitedOut` gets a row whose limited turn end is an API-error session signal alone, in a run with no re-sends.
The row asserts that the run is held past its two-minute deadline,
that the resume line is typed once at the settle plus the five-minute reset,
that the switch is asked once, and that one ended wait is recorded.

## Docs

The package doc, `docs/overview.md` and the `stall-watch-holes` study's preamble and index entry describe the hand-over in place of "left standing".

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
