# Decide what follows the gate times on the new CPU

`farm-new-cpu-ga-cab072-decisions` · Note · feature, farm, gate

Depends on: [`farm-new-cpu-gate-times`](design-farm-new-cpu-gate-times.md)

The report is `docs/research/farm-new-cpu-gate-times.md`.
At 16 threads a landing gate's `tier2` takes 22 and 35 % less wall time on the new CPU, and 23 % less CPU time.

These findings ask for a decision:

- **WSL's thread limit on Septim.** `.wslconfig` holds `processors=16`, so the farm uses half of the 32 threads.
  Raise it to 32 and measure again, or keep it for the desktop's sake. Raising it restarts WSL.
- **`internal/gatecli`'s 39 s.** It is the longest package of a 58 s gate, so more threads alone may not shorten a lone gate.
  Decide whether to look into what it waits for.
- **Two run slots.** Two gates at once took 93 s, against about 116 s in a row. Decide whether to keep two slots once 32 threads are measured.
