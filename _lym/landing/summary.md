# gateslot: weigh a run's time on each machine from the last day's runs

`gateslot.ChooseMachine` kept whole Finalize tier2 runs on the local machine although the farm could finish them sooner.
A reconstruction from the run records of the morning of 2026-12-04 puts the farm at 458 s,
from three farm runs of that gate key on 2026-12-02, against about 336 to 438 s locally.
While whole runs stayed local, nothing on the farm replaced its figure.

## What changes

- A run that started more than a day before the weighing no longer counts toward the weighed run's expected run time.
  This covers both machines' figures, including the expected run time a farm lease request sends.
- The fallback order changes when a host has fewer than three counted runs of the tier and gate key.
  The other host's runs of that key, at least three of them, now come before the host's own runs of the tier under other keys.
  After those come the host's runs of the tier under every key, then the other host's.
- A local slot holder or queue ticket whose tier ran on neither host within the day takes its run time from every retained run.

Records and their retention are unchanged.
The change does not touch the `gate.tiers.tier2.farm` setting.

## Design decisions

- The age bound is the constant `historyMaxAge`, 24 hours.
  The weighed run's own stale figure can still keep it off a host, for at most that long.
  A holder's or ticket's figure taken from older runs has no such limit.
- The other host's figure for the same key outranks the host's other keys,
  because runs under other keys may be far shorter than a run of this one.
  With the age bound, a host can drop below three runs of a key within a day,
  and its short runs would otherwise stand in for a whole run.
- Holders and tickets fall back to older runs only when the last day yields no figure.
  A run time of 0 would read a taken slot as free now,
  while mixing older runs into a recent figure could make the local machine look less busy than it is.

## To check by hand

- Mirror lock-out through the any-key fallback, in `runHistory.expected` in `internal/gateslot/chooser.go`:
  a host's short runs under other keys can stand in for a whole run and send it to the wrong machine.
  The new order prevents this while either host has three runs of the key within the day.
  When neither has, each host with runs of the tier under any key is still weighed from its own mix of them.
- Account of the cause, in the message of the commit that adds the age bound:
  it says the farm never ran the key again and that the stale figure held until the 14-day retention dropped it.
  Run records show the farm taking whole runs on 2026-12-04 from 08:43, once the local slots were busy,
  so the figure kept runs away only while the local wait stayed short.
  The records hold no weighing from the affected runs.
- No test row covers the fallback to retained runs for a holder or queue ticket, in `Placement.localWait`.
- No whole Finalize tier2 run has been observed being placed with this change.
  With `gate.tiers.tier2.farm` true, read the `placement` field of the next such run record:
  it should pick the farm unless the farm is down or its expected finish is later than the local one.

## Merge danger

**Door:** two-way
**Blast radius:** gateslot
