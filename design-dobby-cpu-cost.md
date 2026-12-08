# Make the dobby event-driven: it polls and uses about 15 % of a core while mostly waiting

`dobby-cpu-cost` · Task · enhancement, dobby · running · Code-Burler-Review

## What was seen (Neve, 2026-12-08)

A 10 s `top` sample on Neve, with three to four runs in flight:
the prime's `lym beam dobby` used 44 % of one core, and had used 11 h 25 min of CPU in 73 h since it started (about 15 % of a core on average).
For comparison, `lym batten overview` used about 4 % of a core on average (1 h 54 min in 45 h),
the hub's tmux server about 3 %, and every other `lym` process under 3 % each.

The dobby mostly waits, yet it polls: its loop (`internal/dobbyengine/loop.go`) ticks at batten's `notice_probe_s`,
and each tick lists runs from the prime's status files, reads children, stalls and watches, and judges each run anew.

## Idea (operator, 2026-12-08: the dobby should be event-driven)

- Profile the dobby while runs are in flight (a CPU profile or sampled stacks) to find what each tick costs.
- Make it event-driven: wake on a change to what it reads (inotify on the run status files and the board, creel mail, a pass exit),
  and keep a timer only for deadlines it must meet itself, such as a stall's chase time or the heartbeat.
- A tick with nothing changed does no work.
