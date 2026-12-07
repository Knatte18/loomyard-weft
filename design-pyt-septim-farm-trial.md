# Trial a Python hub gate run on the septim farm

`pyt-septim-farm-trial` · Task · research, farm, gate · running · Code-Burler-Review

## What was seen (2026-12-07)

lym's tests cover Python on a local farm: the uv-python toolchain and JUnit reading against real pytest (`3faabea7f`).
The Python hub `pyt` has run darn and tapestry tasks with no lym fault, but every gate call ran locally:
no Python gate run has reached the real gate farm on septim.

Operator decision (2026-12-07): Python counts as fully supported only after a run on the farm.
The septim farm is on, and the operator lifted the park the same day.

## Work

- The ly orch briefs pyt:orch over creel to file and release one darn task on its `tally` package,
  whose gate calls go to the septim farm, not to the local host.
- Exactly 1 run on pyt, with its gate calls at tiers 1 and 2 on the farm; no other runs.
- pyt:orch posts every lym fault it meets, and a final report naming the farm host each gate call ran on,
  the uv-python toolchain it provisioned, and the pytest counts the farm read back.
- The ly orch files each fault as a task in the `python` project, and the report lands as a short note in `docs/research/`.
