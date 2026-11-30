# Run startup spends half its minute idle between rows

`run-startup-idle-gaps` · Note · enhancement, batten, dobby, fabric

## Seen

`run-watch-no-landed-line` (2026-11-30, darn speed) took 1m38s from start to Run-Shed.
Its batten rows, from `lym batten status`:

| Row | Started | Done |
| --- | --- | --- |
| Worktree-Create | 19:17:00 | 19:17:36 |
| Seed-Child | 19:17:59 | 19:17:59 |
| Open-Window | 19:18:09 | 19:18:10 |
| Seed-IDE | 19:18:33 | 19:18:33 |
| Open-IDE | 19:18:38 | 19:18:38 |

The rows themselves take about 40 s, Worktree-Create almost all of it.
The rest, about 55 s, is idle gaps of 10 to 23 s between rows.
The timing report's `setup` phase, 5 to 54 s per run, does not show these gaps.

## Likely cause

A batten pass ends after a setup row, and nothing wakes dobby to give the next one.
`planPass` in `internal/dobbyengine/passes.go` ignores a status write that is not later than the run's last pass exit,
so the pass's own writes never trigger the next pass.
A pass exit is no file event, so the loop in `internal/dobbyengine/loop.go` sleeps until its probe timer:
`wait = max(wait, d.probe, wakeFloor)`, with `notice_probe_s` defaulting to 30 s.
Each gap is the rest of that 30 s cycle.
The same wait follows every pass that ends without a later write, so it also costs time after startup, on every pass boundary.

## Idea

- Wake the loop when a pass it spawned exits, and plan the run's next pass at once.
- Or run the setup rows back to back in one pass.
- Look at what Worktree-Create spends its 36 s on, such as fabric add, fetch or the records worktree.
- Count the gaps into the timing report's `setup` phase.
