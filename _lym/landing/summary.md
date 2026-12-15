# Scale the orch reserve by the time left to the seven-day reset

## What changes

With pacing on, an account the hub's orchs run on is kept for them past a seven-day percentage.
That percentage was the fixed `claude.pacing.orch_reserve`, 85 by default.
Close to the reset it held an account back for room the orchs could no longer use:
an account at 87 % with about 21 h to its reset sent every task session to the other account, which reached 94 %.

The percentage is now 100 less the room the orch sessions on the account are forecast to need until its seven-day reset.
That room is their measured rate times the hours to the reset, so the reserve shrinks as the reset nears.
`claude.pacing.orch_reserve` stays as the least percentage the account is kept past.
It alone decides while no orch rate is measured, so a hub without orch samples behaves as before.
A task session still takes a kept account when no other logged-in account admits it, and an orch's own session is never held.

## Design decisions

- **The rate** comes from `orchWeekRate` in `forecast.go`.
  It reads the samples of the seven-day period the latest sample lies in, and the whole log counts, not `rate_span`,
  since the seven-day percentage ticks far more slowly than the five-hour one.
  Each pair of consecutive samples that holds an orch gives the orchs their share of the rise:
  the rise split evenly over the launches active at the later sample, once per orch among them.
- **The divisor** is the wall time from the first sample pair an orch ran in to now.
  Hours after that in which no orch ran count as hours they used nothing, and hours before it do not dilute the rate.
- **A window that never rose** over the pairs the orchs ran in counts one point, the tick it lacks, so a flat reading still yields a rate.
- **The rate is measured** only when the orchs' summed active time reaches `claude.pacing.minimum_active_time`.
  Below that the account is kept past `orch_reserve` alone.
- **The count is machine-wide:** every orch on the account counts, whichever hub it serves, since they all draw on the same seven-day window.
  The limit is `max(orch_reserve, 100 - need)`, so a larger count only raises the reserve within the key's bound and never lowers it under the key.
- **`holdOrchReserve`** reads the limit per candidate from the new `pickCandidate.orchLimit`.
  Its refusal text shows the computed percentage.
  The `orch reserve:` line of the accounts listing shows it too and, when a rate is measured, the rate behind it.
- **`orch_reserve` is reinterpreted** from the fixed reserve to the floor of the computed one.
  The key's name, default and bounds are unchanged, so no config migration is needed.

## To check

- The `orch reserve:` line of the accounts listing and the held-account refusal text read as intended on a live hub with orchs running;
  the `orch reserve:` line is pinned only for the case with no measured rate, so the measured-rate line and the refusal text have no test.
- The reserve counts the orchs of every hub on the account: the diff has no hub filter, and no test covers a second hub.
  Confirm that a machine with several hubs on one account reserves what you expect.

`TestHoldOrchReserve` pins the hold against the orch rate, the floor, the missing-rate fallback,
numbered orch strands such as `orch-2`, the hours before the first orch pair, a flat window, too little active time, and samples of an earlier week.
It was not run in the writing of this description.

## Docs

`docs/overview.md`, `docs/reference/claude-accounts.md`, the `doc.go` of `claudeengine`, the `PacingConfig` field comment and `template.yaml` describe the new rule.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
