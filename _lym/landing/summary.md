# Resume an API-error stall on the usage limit at the limit's reset

A session whose turn ends on the provider's usage limit reads as stalled with cause api-error.
Claude's event parser yields no held turn end from a `StopFailure` line, so `Wait` never started its usage-limit wait for such a stall.
In a run whose spec sets no `APIErrorRetries`, the stall then stood until the run deadline, and nothing sent the resume line at the reset.

`boundAPIErrorStall` in `internal/shuttleengine/apierrorretry.go` now reads the pending turn end's transcript for the usage limit and, when it finds one, hands the stall to the account switch, as a held turn end's limit already goes.
The switch either relaunches the session under another account, or the turn end is held uncounted until the limit's capped reset, when its turn is sent again once.
Either way the stall is over, and a re-send it already had is forgotten.
The stall stands as before only when the limit is read and no switch takes it, and the run deadline still bounds it.

## Design decisions

- The limit's transcript entry can land after the turn end's own line.
  The limit is therefore read once the turn end has stood for `apiErrorRetryBackoff`, and read again just before the run would re-send or end on the stall.
  `apiErrorWatch.limitRead` records that the first reading was taken, and a new turn end resets it.
- A limited stall no longer takes the API-error re-send or the end on a re-sent stall.
  No re-send before the reset mends it, so the bound's re-send is skipped in favour of the switch.
- `takeAPIErrorLimit` calls `switchAccountAtLimit`, the call a held turn end's limit makes.
  That function's undo of the API-error count now covers a turn end the watch read itself, which its comment says.
- A run with `APIErrorRetries` is unchanged.

## Docs

`docs/overview.md`, `docs/research/README.md`, `docs/research/stall-watch-holes.md` and the package doc in `internal/shuttleengine/doc.go` now say a usage-limit stall goes to the account switch, and is left standing only where no switch takes it.

## Tests

- `TestWait_UsageLimitTheSwitchDoesNotTakeIsWaitedOut` gains a row where the limited turn end is an API-error turn end alone, in a run with no API-error re-sends.
  It expects one send after the reset, one switch ask, one recorded wait and outcome done.
  `limitWaitEngine` gains `signalOnly` for it.
- Two rows of `TestWait_APIErrorRetry` are renamed: a usage-limit stall still stands until the deadline, but only where no account switch takes it.

## Check by hand

- Run the `internal/shuttleengine` tests, in particular `TestWait_UsageLimitTheSwitchDoesNotTakeIsWaitedOut` and `TestWait_APIErrorRetry`, which were not run for this description.
- A live Claude session that ends a turn on the usage limit with no `APIErrorRetries`, to see the resume line at the reset, was not exercised.

## Merge danger

**Door:** two-way
**Blast radius:** shuttleengine
