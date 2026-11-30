# Profile the CPU the hub services use

`hub-services-cpu-profile` · Task · research, loom, dobby, creel · running · Friction-Reflect

## Seen

`docs/research/gate-cpu-study.md` (2026-11-30), from single five-minute windows:
the hub's tmux server and the services under it took 12 % of busy CPU.
`lym` outside test binaries took 210 CPU-seconds in 280 s: `loom step` 77, `beam dobby` 40, `batten overview` 34, `creel daemon` 16.
One `lym loom step` process ran at 100 to 126 % of a CPU for about 50 s.
A third of all CPU time is kernel time, with about 1 200 processes and threads created per second while gates run.

## Idea

A darn docs run profiles what `lym loom step` computes at a full CPU, and what `beam dobby`, `batten overview` and `creel daemon` spend while idle, with CPU profiles over two windows of at most 10 minutes each.
It proposes fixes as notes in this project.
