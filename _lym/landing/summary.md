# Name the start, events file and hub in tenter budget alerts

A tenter budget alert did not identify the program, start or hub behind it,
so the session receiving it could not tell which start it was or whether it was its own hub's.
A relay forward of a line the dobby handed to it also had an empty sender.

- The alert now also names tenter's id of the start, the events file it was read from and the hub whose dobby read it.
  It also says that every hub whose tenter policy names that file writes to it, so the start may be another hub's.
  `docs/tenter-network.md` says the same.
- A relay forward of a line handed in with no sender now names the relay's own program as its sender.
- `dobbyengine.Geometry` gains `HubName`, the hub directory's name without its suffix, which `hubgeom` fills.

Closes #510

## Limits and design decisions

- The alert still names no program, strand or run, and it is not routed to the hub that made the start.
  Both need a start label that the caller sets in tenter.
- There is still one line per `session_bytes` and `daily_bytes` event, with no new daily cap.
  Tenter writes one `session_bytes` event per start, so repeated `session_bytes` lines come from separate starts.

## To check by hand

- No alert or relay forward was observed from a live hub.
- Hub name in the alert, `tenterBudgetLine` (`internal/dobbyengine/tenterbudget.go`):
  naming the hub by its container directory (`lym-test-LYMHUB`) instead of its name (`lym-test`) would be wrong.
  `DobbyGeometry` (`internal/hubgeom/dobbygeom.go`) now trims the suffix, and its test covers that.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
