# Board README: queue numbers only on startable tasks, and a settings section

`board-readme-views` · Task · enhancement, board, config · running · Code-Burler-Review

## From note `readme-queue-number-ready-only`

### Seen (operator, 2026-11-29)

The board README showed `q1` on `keep-landed-run-records`, a task in layer D that waits on three unlanded dependencies.
Its place is right: a released task keeps its release order while it waits, and starts ahead of later releases once nothing holds it.
But a front number on a task that cannot start reads as if it starts next.

### Idea

Show the queue number only on a task nothing holds, and number those in start order;
mark a waiting task with what holds it, such as `after <slug>`, and keep its release place out of sight.

## From note `bolt-readme-settings-section`

### Build

Show the settings an operator acts on in the Bolt README.
The study and its sample are in `docs/research/bolt-readme-settings-study.md`.

- Add a `## Settings` table to the README header, replacing the `Hub-wide default` line:
  one row for the root and each open beam with `beam.autonomy`, `beam.pull_request`,
  the window mode in force (`beam.window_placement`, else `desktop.window_placement`) and `beam.max_runs`.
- Under it, once: `gate.slots`, `board.default_recipe` and the default run profiles.
- Name the machine the values were read on.
- A failed read costs its own cell, not the whole section.
- README section mode lines keep only parent branch and beam PR; project files add window mode and `max_runs`.
- Re-render the board after a `lym config` write that touches a shown key, in any layer; a failed render only warns.

