# Autonomy levels with clear lym-level rules, and triage cadence per beam

`autonomy-levels-rules` · Task · sketch, orch, dobby, heddle, board, docs · starting · Worktree-Create

Decision record: [Sketch](decision-autonomy-levels-rules.md)

## Operator's wish (2026-12-04)

1. The level name `on` (`beam.autonomy: true`) is vague: it and `full` both read as full autonomy, and only `full` is.
2. `full` must be full: an orch under it can run overnight and builds every buildable note itself, never stopping to ask, triage included.
3. How soon notes are triaged differs per hub and per beam.
   In loomyard many bug and enhancement notes come in, so the orch must not be woken for each; it triages them in clusters.
   In some beams of other hubs, such as Models, each bug or E-note an agent files should be triaged at once.
4. What each level allows is decided by clear rules at lym level, not by the orch's reading of prose.

## Idea

- Rename the levels so each name says what it allows, for example `off`, `halts` (the orch settles halts and run-level calls, the operator still decides releases and design) and `full`.
  Migrate `true` and the old names, as `unattended` was migrated to `full`.
- One table in lym states per level every action the orch may take without the operator:
  settling each stop class (the settlement table in `internal/stopclass` today), and the board and config actions:
  promoting and releasing notes, making motif tasks, projects and raddle splits, moving the queue, changing config, accepting review rounds.
  The orch role, `role-autonomy.md`, the docs and the refusals lym gives are rendered from or checked against that table, so they cannot drift apart.
- Triage cadence is a beam setting of its own, read up the beam chain like the other beam settings:
  `immediate` wakes the orch for each note an agent files under that beam; `batch` collects them and sends one triage line per interval or note count.
  Which note types it covers is part of the setting.
  The cadence is independent of the level: it says when the orch triages, the level says what triage may release.
