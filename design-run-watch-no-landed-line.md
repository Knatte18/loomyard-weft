# Run watch reports every landing; only land_notice should

`run-watch-no-landed-line` · Note · bug, dobby

## Seen

`internal/dobbyengine/runwatch.go` `watchStop` counts `runfsm.Landed` as a stop, so under `beam.run_watch: stops`, the default, dobby mails the orch a `[run watch] <slug>: landed` line for every landing.
`beam.land_notice` is then redundant: the orch hears of every landing whether or not it asked.

## Operator decision (2026-11-30)

A landing reaches the orch only when `beam.land_notice` is on for that run; that is what the setting is for.

## Idea

Drop `Landed` from the states `watchStop` reports, so a landing sends no run-watch line; keep the land notice as the only landing mail.
Update the orch role's notices section, which says a `landed` run-watch line reports a landing.
