# Find where arras and darn runs can save more time

`run-time-savings-study` · Task · research, loom, shed, landing, gate, report · starting · Worktree-Create

## Goal

Find where an arras run and a darn run still spend time they need not, and how much each place would save.
Darn active time per landed run is down to about 30 to 40 minutes, mostly from a shorter Write and the gate farm.
This study looks for the next savings.

## What to read

- `lym report timing --since <date> --format markdown` and `--format json`, from the hub's prime worktree,
  over the last 14 days: time per phase, per row and per run, with sleep and waits apart.
- `lym report cost --since <date> --format markdown` for hours per recipe and profile.
- `lym report fixers` for how long gate fixers take and how often the gate hands work back.
- `lym report landed` and the kept records of a few landed runs of each recipe, chosen among the slowest and the median.
- The code of the rows that take the most time, to see why:
  the recipes and drivers under `internal/shed*`, `internal/landingshed`, `internal/darnengine`, the parent lock and the gate.

## Where to look

- Idle time between rows: a row done while the next waits on a poll, a spawn or a lock.
- Finalize and the parent lock: what they wait on, and what could run before the lock is taken.
- Gate runs: repeated tiers over the same tree, tiers run in sequence that could overlap, queueing on the farm.
- Review rounds: rounds that changed nothing, and reviewers started one after another that could run side by side.
- Agent start-up: the time from spawn to first useful output, and context loaded that the row never uses.
- Arras alone: Plan and its review, and the cost of each card or batch beyond its work.

## Caps

- No runs, trials or benches: the writer only reads reports, records and code.
- No change to code or config; the run lands one report.
- The writer runs every `lym report` verb from its own pane, against the hub's prime worktree through `env -C`.

## Output

A report under `docs/` that lists each place found, ranked by minutes saved per run across a typical day's landings.
Each place carries the evidence (report figures, record or code location), the proposed change, and a rough size of that change.
Each proposal the report ranks worth doing is also filed as a note on the board, one finding per note.
