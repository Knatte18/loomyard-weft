# A fresh auto launch waits for an account with room for its whole session

Account admission judged a fresh launch by the account's forecast burn over `claude.pacing.horizon`, one hour by default.
An agent admitted late in a five-hour or weekly window could therefore meet the usage limit partway through its work and stop mid-row.
A fresh launch in a task worktree on `auto` is now also judged by how long its own session is expected to run.

## Behaviour

- Each session of a run that ends done adds its span, start to end, to the hub's session history.
  A span is keyed by the run's recipe and profile, the row the run was at and the session's role.
  The history keeps the ten newest spans per key.
- Before a fresh launch asks for account room, the runner's launch estimate reads the median span of the launch's key.
  With fewer than three spans the time is unknown and admission is unchanged.
- With a known time, `ReserveLaunchRoom` forecasts each window of an account to the session's expected end, or to the window's reset when that comes first.
  The session's rate is added to the burn of the active launches and open reservations.
  The five-hour window may reach at most `claude.pacing.five_hour_target`, and the seven-day window at most its limit of 100 %.
- An account that admits by the horizon forecast but lacks that room is refused with a reason such as
  `five_hour forecasts 114% by the end of the session's expected 4h00m, over the target of 95%`.
  It ranks among the refusing accounts, so the pick takes another account with room.
  With none, the launch waits for room as a refused launch already does, and the wait shows in the account overview with that reason.

At 50 % used, four hours to the five-hour reset, 8 points an hour per session and one session running,
the one-hour forecast admits a new session at 66 %.
A session expected to run four hours forecasts 114 % and now waits.

## Design decisions

- The estimate is a time, not a percentage.
  The usage records hold tokens and cost, which do not convert to window points;
  the account's sample log already measures points an hour per kind and model.
  Expected time multiplied by that rate gives the session's points in the account's own measure.
- The spans are wall-clock time, including idle waits such as a session waiting for a reply.
  That overstates a session's burn, so the check errs towards waiting rather than towards a stop at the limit.
- The fit check is added to the horizon forecast, never put in its place.
  A session shorter than the horizon is judged as today, so the change never admits a launch today's forecast refuses.
- The key adds the session's role to the row, recipe and profile, because a row's producer and its fixers run for different lengths.
  The row is the run's current row as the run's status names it, the same value the session usage record stores.
- Only sessions that ended done add a span: a stopped, timed-out or died session tells nothing of how long its work takes.
- The history lives under the hub's board-level `.lym`, at `usage/session-history.json`, as a cache a fresh machine starts without.
  It is per hub, since one project's rows run for other lengths than another's.
  It is written at session end, so judging a launch reads one small file and no archived records.
- `shuttleengine` gains `Runner.SetLaunchEstimate`, and `LaunchRoomKeeper.ReserveLaunchRoom` takes the expected time.
  Every runner that records session usage also sets the estimate, from `shedadapters.LaunchEstimator`.
- The run's first launch still takes the reservation made when its run started, unjudged by its expected time, as before.
  A launch under a letter, a resume, and orch or operator sessions still never wait.

## To check by hand

- `fitOrder` in `internal/shuttleengine/claudeengine/pickorder.go` moves accounts refused by the fit check behind the admitting ones with a stable sort.
  Check that blocked accounts stay last and that the pick record lists the fit refusal as the candidate's reason.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
