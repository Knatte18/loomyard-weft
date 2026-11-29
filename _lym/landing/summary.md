# Bring the README up to date with landing, reviews, recipes and commands

`README.md` had fallen behind the code.
It stays an entry point that links to `docs/` for depth.
Documentation only: no Go code changes.

Corrected statements:

- A landing on a GitHub repository waits for approval or a merge on its pull request under the default `beam.pull_request`.
- A spent review budget no longer reads as an automatic halt, in the text or in `docs/loomyard-run.svg`.
- Overlapping tasks are ordered by board dependencies.
- Codex is a selectable engine, and its creel hook delivery is no longer described as a trial.
- The recipe table gains `jacquard`, `raddle` and `hardener`.

Added: a table of the main commands, how halts reach the operator, the Slack relay, hibernation and `lym ide`.

`docs/research/readme-refresh-module-layers.md` records each stale statement and what holds, and the research index links it.
It also names what was left as it is: the README's measurements table was not re-verified,
and the opening of `docs/overview.md` and the `lym loom --help` text are themselves stale.

Design decisions:

- No module or architecture figure is added. The one edit to the existing run figure corrects a false caption.

## Merge danger

**Door:** two-way
**Blast radius:** docs
