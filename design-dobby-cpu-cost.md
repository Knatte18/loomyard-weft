# The prime dobby uses about 15 % of a core on average, 44 % at peak

`dobby-cpu-cost` · Note · enhancement, dobby

## What was seen (Neve, 2026-12-08)

A 10 s `top` sample on Neve, with three to four runs in flight:
the prime's `lym beam dobby` used 44 % of one core, and had used 11 h 25 min of CPU in 73 h since it started (about 15 % of a core on average).
For comparison, `lym batten overview` used about 4 % of a core on average (1 h 54 min in 45 h),
the hub's tmux server about 3 %, and every other `lym` process under 3 % each.

## Idea

Profile the dobby (`go tool pprof` on a CPU profile, or a sampled stack) while runs are in flight,
find what it does on each tick that costs this much, such as re-reading the board, run states or logs from disk,
and make that work incremental or event-driven.
