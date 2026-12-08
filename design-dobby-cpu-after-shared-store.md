# Measure the prime dobby CPU once the shared go-git object store is installed

`dobby-cpu-after-shared-store` · Note · research

Depends on: [`dobby-cpu-cost`](design-dobby-cpu-cost.md)

## Before (2026-12-08, Neve, old binary)

The prime dobby (pid 11215) was sampled from /proc/<pid>/stat and /proc/<pid>/io every 0.5 s for 90 s, with three runs in flight.
Every ~30 s probe tick used one full core for about 12 s, in bursts of ~27 MB read (the records repository pack indexes, 24 MB over 16 packs) at ~1.5 s CPU each.
Over its life: 11 h 25 min CPU in 73 h; rchar 711 GB over 5.4 billion read calls.

## After

Once the landing of dobby-cpu-cost is installed and the dobby re-execs onto it, repeat the same 90 s sample with runs in flight.
Report CPU ticks per probe tick and rchar per tick against the figures above.
If a tick still costs more than a fraction of a second, name what remains: the ~26k small reads per burst seen after each index burst were not traced.