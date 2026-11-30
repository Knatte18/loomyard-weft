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
The rest, about 55 s, is idle gaps of 10 to 23 s between rows, where nothing runs.
The timing report's `setup` phase, 5 to 54 s per run, does not show these gaps.

## Idea

- Find what each gap waits on: a dobby pass interval, a new batten pass per row, or a poll.
- Run the setup rows back to back in one pass, so startup costs only the rows' own time.
- Look at what Worktree-Create spends its 36 s on, such as fabric add, fetch or the records worktree.
- Count the gaps into the timing report's `setup` phase.
