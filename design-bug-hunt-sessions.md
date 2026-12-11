# Bug hunt: sessions, mail and the dobby

`bug-hunt-sessions` · Task · research, reed, shuttle, creel, dobby · starting · Worktree-Create

A read-only bug hunt in one area of lym's code, approved by the operator on 2026-12-11.
Several of the day's bug fixes, such as the sync field that never cleared and the run watch that posted halted for running runs,
were faults no test caught; this hunt looks for more of them before they show.

## Area

Sessions, mail and the dobby: `internal/reedengine`, `shuttleengine`, `shuttlecli`, `creelengine`, `creelcli`, `orchengine`, `orchcli`, `dobbyengine`, `autonomyengine` and `beamcli`.

## What the writer does

- Read the area's packages and the callers that drive them, looking for faults that break a run or lose data:
  races and missed locks, errors swallowed or logged and dropped, state files written without an atomic replace,
  a stale record read as current, a retry or wait with no bound, a path built from session-writable input without a check,
  and a doc comment or package doc that says something the code does not do.
- Confirm each fault in the code by reading it, citing file and line; run no test, bench, model session or lym verb that writes.
- File each confirmed fault as its own bug note with `lym board upsert`, `"kind":"note"`, the label `bug` and the module labels it touches,
  its body stating what the code does, where, and what goes wrong, with no fix design beyond one line.
  File at most 12 notes; rank by harm and drop the rest into the report.
  Before filing, run `lym board find --text` for the fault and skip one an open entry already holds.
- Commit a report at `docs/research/bug-hunt-sessions.md`: the packages read, each filed note's slug with one line, the faults left unfiled and why,
  and the places read and found sound.

## Caps

One writer session, reading code only.
No measurements, no model runs, no repeats.
