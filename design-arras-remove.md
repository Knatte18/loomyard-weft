# Remove the retired arras recipe from the whole repository

`arras-remove` · Task · enhancement, shed, loom, board, profiles, config, docs · running · Code-Burler-Review

Depends on: [`language-table-plan`](design-language-table-plan.md)

## Seen (operator, 2026-12-05)

The `arras` recipe is retired, yet it is still in use, only not visible.
Outside the research reports, `arras` still appears in `internal/loomrecipe`, `internal/boardengine`, `internal/battencli`,
`internal/runprofile`, `internal/shedcli`, `internal/loomcli`, `internal/shedrun`, `internal/configsync`, `internal/configreg`,
`internal/loomshed`, `internal/beamcli`, `contracts/recipes`, `docs/reference` and `docs/overview.md`.

## Idea

Remove the `arras` recipe from the whole repository: its recipe file, its registration, its profiles,
every code path that reads or names it, its config keys, and its lines in the docs and contracts.
Find what still selects it today, and say in the change description what took its place.
A board entry or stored record that names `recipe: arras` is refused or read as an unknown recipe, as any other unknown name is.
Research reports under `docs/research` stay as they are: they record past runs.

This frees the name for the rename of `jacquard`, which waits on this task.
