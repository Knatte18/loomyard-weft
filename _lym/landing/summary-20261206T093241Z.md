# Lift the fallback cap once an account's five-hour reading has reset

An account whose sessions have no measured rate yet takes at most `claude.pacing.fallback_cap` active launches and open reservations.
Until now that cap held even when the account's five-hour reading had reset since it was taken.
The forecast already reads such a window as fresh, at 0 % used with its whole length left, so the cap only made a further session wait for a running one to end.
Such an account could have a recent seven-day reading and plenty of room in both windows.

The cap now holds an unrated account only while it has a live five-hour reading (one whose reset is still ahead) or no five-hour reading at all.
Once the five-hour reading has reset, the account admits by the five-hour forecast and the seven-day limit alone, and `beam.max_runs` still bounds the runs.

## Design decisions

- An account with no reading at all keeps the cap.
  Nothing is known of its usage, so the cap still guards it.
- An account whose readings never held a five-hour window keeps the cap too.
  The change lifts the cap only for a five-hour reading that has reset, the case the fresh-window reading covers.
- The engine does not take a usage reading of its own.
  Readings still come only from a running session's status line.
  Reading usage directly would need a new call to Claude's usage endpoint with the account's login, which is a separate change.

## Changes

- `internal/shuttleengine/claudeengine/forecast.go`: `refusalUntil` skips the fallback cap when `fiveHourResetSinceRead` reports a five-hour reading whose reset has passed.
- `forecast_test.go`: two new rows in `TestAccountForecast_Refusal`.
  One shows an unrated account with a reset five-hour reading admitting a fifth session; it fails without the fix.
  The other shows an account with no reading still refusing a third session.
- The doc comments in `doc.go`, `accountreserve.go` and `pacing.go`, and the `fallback_cap` comment in `template.yaml`, now state the exception.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
