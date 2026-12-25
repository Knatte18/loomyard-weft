## Goal

```markdown
## Aim

The autonomy modes have one set of names, the same in code, config, messages and docs.
Today the button says auto, the config says `halts` and `full`, and people say "full auto".

## Operator decision (2026-12-24)

| Name | What it is | Today |
|---|---|---|
| auto off | the auto button is off: `beam.autonomy: off` | `halts` |
| auto on | the auto button is on: `beam.autonomy: on` | `full` |
| full auto | auto on and the operator is away: the most automatic mode there is | no name |

"Full auto" for the `full` level alone is misleading, since the orch still asks the operator while they are present.
The names go into the code, not only into the texts.

## What to change

- The level values `halts` and `full` become `off` and `on`, in `internal/stopclass`, the config key `beam.autonomy`,
  the cells of `beam.autonomy_cells` such as `cancel@full`, a task's `run_settings`, and every verb's input and output.
- The Go names follow: `LevelHalts` and `AutonomyHalts` become `LevelOff` and `AutonomyOff`, `LevelFull` and `AutonomyFull` become `LevelOn` and `AutonomyOn`.
- The autonomy table's two columns, the orch role's files, the stencils, the PATTERN entries, the docs, help texts and messages.
- The glossary, full and core: `auto off`, `auto on` and `full auto` replace `halts` and `full autonomy`,
  and `halts`, `full autonomy` and "auto full" stand there as words not to use.
- "Full auto" is said only where the operator is also away. It is no stored value: it follows from the level and the away mark.

Do the rename by script, and read each hit of the plain words `halts` and `full` by itself: most of them mean something else, such as a run that halts.

## Config that is already stored

- A hub's config, a beam's config and a board entry's `run_settings` may hold the old values, also in hubs on other machines and in hubs not reconciled for a while.
  Reading an old value gives the same mode as today, and the config reconcile rewrites it.
  A deploy never turns auto off or on in a hub.
- `off` was once a level of its own, dropped since: `removedAutonomyLevels` in `internal/dobbyengine/autonomycells.go`
  and the fold in `autonomyfold.go` drop a cell at it.
  A stored `@off` cell from that time must not come to life as a cell of the new `off`.
  Say in the change description how the two are told apart.
- `on` and `off` are read as booleans by some YAML readers. Write them so that lym's own reader takes them as text, with a test.

## What stays

- What each mode does, and which steps each gives the orch.
- The two buttons on the status bar, auto and away.
- `docs/research` and `docs/benchmarks`, which are records.

## Order

This is a rename, so nothing else runs while it does: it waits for every task released before it,
and a task made before it lands waits for it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - editor-save-of-off-cell-lost-in-unmarked-file (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
