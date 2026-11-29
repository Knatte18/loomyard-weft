# Study: which hub and beam settings the Bolt README should show

`bolt-readme-settings-study` · Task · research, board, config · starting · Worktree-Create

## Seen (operator, 2026-11-29)

Window placement is set per beam through `beam.window_placement`, with `desktop.window_placement` as the machine's default.
It was `off` everywhere, so the landed KDE placement did nothing, and nothing the operator reads showed it.
The orch set `next` on the prime; the operator wants settings like this one rendered in the Bolt README beside the board.

## Study

Find which settings are useful and relevant to show in the Bolt README, and how.

- List the settings an operator acts on or is surprised by, per hub, per beam and per machine:
  candidates such as `beam.window_placement`, `beam.autonomy` and its level, `beam.max_runs`, `gate.slots`, `beam.run_watch`, PR review, the default recipe and profile.
  Read the config templates and the board's README renderer (`internal/boardengine`) for what exists and what is rendered today.
- For each, state why it belongs or does not, where its value is read from (layer and chain),
  and whether it differs per beam so the README shows it per beam or once.
- Propose the README section: its place, its layout and a sample rendered from this hub's current values.
- Name the cost: what the renderer must read, and when the README is rendered again after a config change.

## Bounds

A read-only study of code and config: no runs, no trials, no agent sessions beyond the run's own.
The report lands under `docs/research/` and files the build as a note; it changes no code.
