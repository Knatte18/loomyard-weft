# Name the bundled-fixes project in board.bundled_fixes_project

The autonomy module releases a draft task in an open, non-beam project only together with that project,
once every draft member qualifies.
That rule also caught the project bundled fixes go to, since the board config had no key naming it,
so one fix there waited for every other draft fix in the project.

The new board key `board.bundled_fixes_project` names that project by slug, `""` (none) in the template.
A draft task in the named project is released on its own again.

## Changes

- `internal/boardengine`: the key in `template.yaml`, the `Config.BundledFixesProject` field,
  the `BundledFixesProjectKey` constant and its cross-pair category.
- `internal/autonomyengine`: `Deps.Board` now returns the board's `Config` in place of its `Vocabulary`,
  so the release reads both the label vocabulary and the bundled-fixes project from one load.
  `planReleases` takes the project's slug.
- `internal/beamcli`: `moduleBoard` returns the loaded config.
- The triage role text and the triage agent's prompt name the key
  instead of "the project the hub's board rules name for bundled fixes".
- `docs/overview.md` and the `autonomyengine` package doc state the key and the exception.

## Design decisions

- The key holds one slug, not a list.
- An empty value names no project, so a hub that does not set the key releases as before.

## Tests

`TestModule_ReleasesTheDraftTasksAtFull` gains a bundled-fixes project with two draft members,
one of which does not qualify on the first tick.
The qualifying member is released on its own on that tick, and the other once it qualifies.
`TestConfigTemplate_ResolvesToDefaults` gains a row for the key's empty default.

## To check

A hub whose board rules name a bundled-fixes project needs `board.bundled_fixes_project` set in its `board.yaml`.
Until it is, draft tasks there still wait for their project.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy
