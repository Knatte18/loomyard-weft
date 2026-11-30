# Run watch reports every landing; only land_notice should

`run-watch-no-landed-line` · Task · bug, dobby · running · Friction-Reflect

## Seen

`internal/dobbyengine/runwatch.go` `watchStop` counts `runfsm.Landed` as a stop, so under `beam.run_watch: stops`, the default, dobby mails the orch a `[run watch] <slug>: landed` line for every landing.
`beam.land_notice` is then redundant: the orch hears of every landing whether or not it asked.

## Operator decision (2026-11-30)

`beam.land_notice` is the one setting for landing mail.
It is set as a hub default, `on` in the prime's `beam.yaml` for every task, not per task; a task may still turn it off.
Run watch reports no landing.

## Idea

Drop `Landed` from the states `watchStop` reports, so a landing sends no run-watch line.
Check that `land_notice: on` set in the prime's `beam.yaml` reaches every task as its hub value, and say so in the setting's help.
Update the orch role's notices section, which says a `landed` run-watch line reports a landing, and its rule to set `land_notice` per task.
