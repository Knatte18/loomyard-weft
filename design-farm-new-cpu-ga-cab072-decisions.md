# Decide what follows the gate times on the new CPU

`farm-new-cpu-ga-cab072-decisions` · Note · feature, farm, gate

Depends on: [`farm-32-threads-gate-times`](design-farm-32-threads-gate-times.md)

The report is `docs/research/farm-new-cpu-gate-times.md`.
The operator raised WSL on Septim to 32 threads on 2026-12-25, and `farm-32-threads-gate-times` measures it.

These findings ask for a decision once its figures are in:

- **`internal/gatecli`, 39 s of a 58 s gate at 16 threads.** It is the longest package, so more threads alone may not shorten a lone gate.
  Decide whether to look into what it waits for.
- **Two run slots.** At 16 threads two gates at once took 93 s, against about 116 s in a row.
  Decide whether more slots pay off at 32 threads.
