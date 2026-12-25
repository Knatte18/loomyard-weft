# Break runs on purpose in lyt and see what recovers by itself

`run-fault-trial` · Task · research, dobby, farm · draft

Depends on: [`septim-memory-test`](design-septim-memory-test.md), [`burler-fix-halt-no-cause`](design-burler-fix-halt-no-cause.md), [`farm-refusal-hides-guard-step`](design-farm-refusal-hides-guard-step.md), [`weave-batch-gate-parent-merge`](design-weave-batch-gate-parent-merge.md), [`intake-start-cut-off`](design-intake-start-cut-off.md)

## Operator decision (2026-12-25)

Trial approved: break runs on purpose in the sandbox hub `lyt`, and see what recovers without a person.

It stays a draft until both hold:

- the fixes of the farm, gate and stop faults among the GitHub issues 538 to 554 have landed;
- the operator has deployed them, since the hub `lyt` runs the installed `lym`.

## Question

Which faults does a run at `full` recover from by itself, which stop it with a reason that names the cause, and which leave it stuck or blame the code?

## What to run

Eight small tasks in `lyt` at most, on the default recipe and models, one fault each, no repeats:

1. The farm is switched off for the hub during a gate, with `lym config gate --set farm.enabled=false` in `lyt`, and on again after ten minutes.
2. The farm is off from the start of a run.
3. A writer's session process is ended in the middle of its turn.
4. The run's driver process is ended.
5. The hub's dobby is ended while a run lands.
6. The creel daemon is ended while an agent waits for a reply.
7. The parent branch moves with a conflicting change right before the landing gate.
8. A test in the task's package fails every other time.

A fault may be left out when it cannot be made without breaking a rule below; the report says so.

## Who runs it

The writer runs every command from its own pane, against the primes and worktrees of `lyt` only.
For this trial it may end processes, but only those it has first shown to belong to `lyt`.
Every other rule and shell guard of the writer holds.

## Never

- Touch a process, a config or a run of any other hub on this machine.
- Touch Septim, its farm server or the machine's network settings; the farm is switched off only through the config of `lyt`.
- Repair a broken run before the report has its state.

## Report

For each fault: what was broken and when, what lym did, how long until the run went on, whether a person had to act, and the exact text of any stop.
End with the faults that need a fix, the worst first, each with the place in the code that decides it.
State the load during each run, and leave `lyt` with no run, no draft and its config as it was.
