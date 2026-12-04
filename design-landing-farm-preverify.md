# Waiting runs pre-verify their landing on the farm

`landing-farm-preverify` · Task · enhancement, landing, farm, gate

Depends on: [`landing-lock-rerun-waste`](design-landing-lock-rerun-waste.md), [`finalize-tiers-off-farm`](design-finalize-tiers-off-farm.md)

## Seen (2026-12-03, operator and landing queue on main)

Eleven runs stood at Finalize, each waiting up to 30 minutes for the parent lock while the holder ran its whole finalize verify, about ten minutes a pass.
The farm `septim` was connected meanwhile with two slots and often no active run:
the listener showed `active_runs: 0` while runs queued on the lock.
A waiting run does no gate work until it holds the lock, so every failure it carries is found only under the lock.
The operator: the farm can help.

## Idea

While a run waits for the parent lock, verify its merge with the parent's current head on the farm,
so the gate under the lock finds most failures already known and fixed:

- A waiting run merges the parent's head into a scratch tree and runs the finalize gate's tiers there, placed on the farm when it has room,
  and starts its fixer on a failure before it reaches the lock.
- Under the lock, a run whose pre-verified head still matches the parent's head lands on that result;
  otherwise the holder's batch gate runs as now.
- The farm's slot count, now fixed at two per 16 threads by `farmserve.DefaultSlots`, becomes a setting, so the operator can give the farm more parallel tier runs.
