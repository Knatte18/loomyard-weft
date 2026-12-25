# Decide what follows the gate times at 32 threads

`farm-32-threads-632a75-decisions` · Note · feature, farm, gate

Depends on: [`farm-32-threads-gate-times`](design-farm-32-threads-gate-times.md)

The report is `docs/research/farm-new-cpu-gate-times.md`, which now holds the round at 32 threads.

These findings ask for a decision:

- **Two gates at once fail on Septim at 32 threads.**
  Both gates of the one pair failed `tier2`, seven tests each, on commits whose pair passed at 16 threads.
  The likely cause, not proven, is Septim's limit on file watches, `fs.inotify.max_user_instances`.
  Decide whether to read and raise it and run a pair again, and whether Septim keeps two run slots at `-p=32` until a pair passes.
- **More than two run slots.**
  A lone gate's tests use about 11 of 32 threads, so there is room, but the figures do not speak for a third slot before a pair passes.
- **`internal/gatecli`, 38 s of a 52 to 54 s gate.**
  It gained under a second from 16 to 32 threads, so it bounds a lone gate.
  Decide whether to look into what it waits for.
- **`TestRun/DevServeKeepsItsOwnPortAndTheDevMarks` in `internal/hubview`** failed once in a lone gate, probably because another process took the port it frees and binds again.
  Decide whether to fix the test.

`farm-new-cpu-ga-cab072-decisions` asks about `internal/gatecli` and the slot count from the round at 16 threads; this note has the newer figures for both.
