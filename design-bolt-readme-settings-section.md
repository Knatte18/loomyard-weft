# The Bolt README shows the settings an operator acts on, per beam

`bolt-readme-settings-section` · Note · enhancement, board, config

## Build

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
