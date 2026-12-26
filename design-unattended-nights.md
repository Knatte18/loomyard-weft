# Neve and Septim run full auto whenever the operator is away, day or night

`unattended-nights` · Project · feature, farm, deploy, dobby, orch

## Aim

Neve and Septim run full auto whenever the operator is away, and a fault in the farm, the network or an agent costs no run and no wait for the operator.

## Operator decision (2026-12-25)

The next days have much spare capacity, and hardening goes first:

1. the farm and gate faults, and the stops that name no cause, among the GitHub issues 538 to 554 are fixed;
2. `run-fault-trial` then breaks runs on purpose in a sandbox hub, and what does not recover by itself becomes new tasks here.

`septim-six-gates` measures whether the farm can take more runs at once.

## Operator decision (2026-12-26)

The project ends with a real night without the operator, once the fixes, `run-fault-trial` and `septim-six-gates` are done.
Afterwards the orch goes through what stopped, what was settled and what waited, and each failure becomes a task here.
The project is finished when such a night costs no run and leaves nothing waiting on the operator that lym could have settled.
