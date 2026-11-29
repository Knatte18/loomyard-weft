# The unattended autonomy level is renamed full, and the glossary admits auto and full auto

`autonomy-level-full` · Task · enhancement, dobby, config, orch, heddle

Depends on: [`pause-lift-own-stops-only`](design-pause-lift-own-stops-only.md), [`config-beam-refuses-unattended`](design-config-beam-refuses-unattended.md)

## Seen

`beam.autonomy` takes `false`, `true` or `unattended` (`internal/dobbyengine/tasksetting.go`, `internal/hubgeom/beammodes.go`).
The operator calls the setting "auto" and its highest level "full", and finds "full" the clearer name (operator, 2026-11-28).
The shipped glossary (`internal/heddleengine/glossary.md`) lists "full auto" among the words never to use for autonomy, and has no line for the `unattended` level.
The hub's `nicknames` heddle entry now reads "auto" as `beam.autonomy` and "auto full" or "full auto" as its `unattended` level.

## Decision (operator, 2026-11-28)

- The level `unattended` is renamed `full` everywhere: the config value, the code's names, the stencils, the orch role texts, the docs and the glossary.
- The glossary's autonomy line drops "full auto" from its never-list, and the glossary gains a line for the `full` level.
- The rename is mechanical and runs alone, after the tasks that write the `unattended` level's rules.

Once it lands, the hub's `nicknames` entry reads "auto full" as the `full` level.
