# Open tapestry.plan.lenses to the local layer for run profiles

`tapestry.plan.lenses` was a guard key in `TapestryConfigSpec`.
A run profile reaches a run through the pair's local layer, so no profile could turn the plan writer's lens forks off or name another fan.
Setting `"lenses": ""` in a profile was refused with "key tapestry.plan.lenses is guard and cannot be set in a local override".
The operator could no longer bench plans with and without the forks per run.

The key now takes a local override, as `loom.code.reviewer_fan` does.
Set, the lead explores, one fork writes the plan and one fork per lens reviews it.
Empty, the lead writes the plan alone with no forks.

## What changes

- `internal/loomengine/tapestry.go`: `plan.lenses` is category none instead of guard.
  `LoadTapestryConfig` now checks the key's value against the fan names `lenses.yaml` defines, next to the three plan fan keys.
  A local value therefore names only a defined fan or `""`.
- `internal/shedrecipe/entries_planwrite.go`: the refusal for a non-string `plan.lenses` names the local layer's sources, the run profile and the task's `run_settings`, as well as `tapestry.yaml`.
- Comments in `tapestry.go` and `config.go` no longer say no local override can turn the lens forks off.
  `config.go` now scopes that sentence to Discussion-Write's forks.
- `pattern/PATTERN-config-layers.md` and `docs/overview.md` record that the key is open and why.
- `internal/configreg/configreg_test.go`: `plan.lenses` moves out of the tapestry guard list.
  The local-layer refusal case now expects `plan: {lenses: ""}` to be accepted.

## Design decisions

- The key is open on the same ground as `loom.code.reviewer_fan`: its value cannot name anything outside the guarded `lenses.yaml`.
- `loom.discussion.lenses` stays guard.
- The `lean` profile in the hub's `profiles.yaml` is unchanged and keeps the plan writer's forks.
  With no Plan-Review round there, the lens forks are the plan's only review.
  The key is opened for benching and for other profiles, not to change `lean`.

## To check by hand

- Run a plan with a profile that sets `tapestry.plan.lenses: ""` and confirm Plan-Write runs without forks.
  Then name an undefined fan and confirm the loader refuses it.
  Neither was run end to end.

## Merge danger

**Door:** two-way
**Blast radius:** tapestry
