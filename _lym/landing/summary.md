# Name the bundled-fixes project in board.bundled_fixes_project

The autonomy module's release of draft tasks sends a task in a project only together with its project,
once every draft member of the project qualifies.
That rule also caught the project bundled fixes go to, since the board config had no way to name it,
so one fix there waited for every other draft fix in the project.

The new board key `board.bundled_fixes_project` names that project by slug, `""` (none) in the template.
A draft task in the named project is released on its own again, as a task in no project is.
Every other project keeps the all-members-together rule.

## Changes

- `internal/boardengine`: `bundled_fixes_project` in `template.yaml`, the `Config.BundledFixesProject` field,
  the `BundledFixesProjectKey` constant, and its cross-pair category, as the board's other keys have.
- `internal/autonomyengine`: `Deps.Board` now returns the board's `Config` in place of its `Vocabulary`,
  so the release reads both the label vocabulary and the bundled-fixes project from one load.
  `planReleases` takes the project's slug and releases a draft task in it on its own.
- `internal/beamcli`: `moduleBoard` returns the loaded config.
- `contracts/orchrole/role-triage.md` and the triage agent's prompt name the key
  instead of "the project the hub's board rules name for bundled fixes".
- `docs/overview.md` and the `autonomyengine` package doc state the key and the exception.

## Design decisions

- The key holds one slug rather than a list: the hub board rules name one project for bundled fixes.
- An empty value names no project, so a hub that does not set the key releases exactly as before.
- The key is cross-pair like every other `board.yaml` key: it decides what is released across pairs,
  so no local override layer may set it.
- The board itself treats the named project like any other: a release of the project still releases all its draft members.
  Only the autonomy module's release plan reads the key.

## Tests

`TestModule_ReleasesTheDraftTasksAtFull` gains a bundled-fixes project with two draft members, one of which does not qualify on the first tick.
The qualifying member is released on its own on that tick, and the other on the next.
`TestConfigTemplate_ResolvesToDefaults` gains a row for the new key's empty default.

## To check

A hub whose board rules name a bundled-fixes project needs `board.bundled_fixes_project` set in its `board.yaml`;
until it is, tasks there still wait for their project.

## Merge danger

**Door:** two-way
**Blast radius:** autonomyengine
