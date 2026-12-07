# Have the piecer's nudge verb wait for the agent's reply and print it

The dobby nudges an agent and reads the reply itself only before idle and row-overrun chases.
Under `beam.autonomy` full, it hands the other stalls (driver, arbiter, gate, verify and unsettled) to a piecer.
That piecer nudged with a bare `lym creel post` and then read the message journal to find the reply.
The piecer's `nudge` verb now posts with `--wait-reply --timeout <wait>`,
so the verb's own output holds the reply, or says that none came.

## Changes

- `internal/dobbyengine/piecer.go`: `startPiecer` sets the wait to half of `beam.piecer_timeout_min`,
  capped at 55 minutes and, when the piecer's engine has a keep-warm cap, at that cap.
- The cap comes through the new `PiecerDeps.KeepWarmCap` seam, wired in `internal/beamcli/dobbyagents.go`
  to the new `shuttleengines.KeepWarmOn`.
  It resolves the caps of the engine the piecer launches on, which can differ from `shuttle.engine`.
  A nil `KeepWarmCap` starts no piecer, like the other required seams.
- `contracts/stencils/beam/beam-template-piecer.md`: the piecer asks an agent through `nudge` when it holds that verb,
  and reads `lym creel log` without it.
  It runs `nudge` in the foreground with the tool timeout from the `foreground-timeout` engine block,
  so `PiecerPrompt` now reads the stencil with `stencilstore.ReadForEngine`.
- `internal/dobbyengine/doc.go`, `docs/overview.md` and the `beam.piecer_timeout_min` comment say how long the nudge waits.

## Design decisions

- The piecer's verb waits, instead of the remaining stalls going under the dobby's own nudge.
  This covers whichever agent the piecer decides to ask.
- The wait is derived from the piecer's time limit and keep-warm cap, so there is no new setting.
- `--wait-reply` posts a message that expects a reply, including when the piecer only tells an agent to carry on.
- The quiet run notice is unchanged:
  while the dobby's nudge will take the idle stall, the notice is already held back from every piecer,
  and the episode reaches a piecer through its stall.

## To check by hand

- A nudge wait longer than the one-hour foreground limit would get `creel post` killed before it prints an outcome
  (`startPiecer` in `internal/dobbyengine/piecer.go`).
  `piecerNudgeWaitCeiling` caps the wait at 55 minutes, which matters when `beam.piecer_timeout_min` is large
  and the engine has no keep-warm cap.
  The changed tests exercise the keep-warm cap and not this ceiling.

## Merge danger

**Door:** two-way
**Blast radius:** piecer
