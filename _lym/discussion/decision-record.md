## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): Remove arras whole, with every path reached only through it

Decision: Take the full removal: the recipe and its names, the split perch (loom.split.* keys, loomengine PerchSplit/SplitConfig, the Raddle-Review segment's rows), raddle perch mode (RaddleModePerch, loomrecipe.HoldsSplitPerch, the RaddleWrite SplitPerch seam, raddleparser's Perch flag and perch-outcome check, the raddle-approve and propose perch branches, the decision verbs' perch refusals), the family filing (convertRunEntry/endsAsFamilyProject, shedrun's filing mark and battencli's reads), the loom-rubric-raddle-review stencil, stopclass ActionSplitApproval with its row in the orch texts, and the hub profiles' arras blocks and defaults.arras through a reinterpretation that drops them. Land it in the separate commits planned: recipe, split perch and perch mode, family filing, profiles.

Rationale: The operator wants arras gone from the whole repository because it is still in use while hidden (2026-12-05); machinery reached only through a retired recipe is the same hidden use, and nothing selects it today.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
