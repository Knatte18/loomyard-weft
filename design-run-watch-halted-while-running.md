# Run watch posts halted for a run at Code-Bouncer that is running

`run-watch-halted-while-running` · Task · bug, dobby · running · Code-Burler-Review

## Seen

On 2026-12-11 the dobby's run watch posted three stop lines for runs that were running, each at Code-Bouncer:

- `[run watch] orch-exit-resumes: halted; batten running at Run-Shed; child running at Code-Bouncer; since 2026-12-11T08:15:11Z`
- `[run watch] reed-replay-rewrap: halted; batten running at Run-Shed; child running at Code-Bouncer; since 2026-12-11T08:50:03Z`
- the same for `reed-replay-rewrap` again, since 08:58:31Z.

A `lym batten status` read right after each showed `state: running`, an empty `error` and no pause reason.
The line's derived state (`runfsm.State(reading.Run)`) reads `halted` while batten and the child both read running,
and `watchStop` in `internal/dobbyengine/runwatch.go` takes a derived `Halted` as a stop on its own.
Each such line wakes the orch through the autonomy module for a stop that is not there.

## Idea

Find why the derived state reads halted around a Code-Bouncer step while batten and the child run,
and make the run watch post a stop only for a run that stopped.
