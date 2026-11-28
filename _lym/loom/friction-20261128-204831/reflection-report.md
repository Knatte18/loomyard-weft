# Reflection report — landing-queue-batch

## Filed

- https://github.com/Knatte18/loomyard/issues/306 (bug):
  Parent-Align halts the run when the run pusher pushes the fixer's own commit.
  From `loom-halt.md`.
- https://github.com/Knatte18/loomyard/issues/307 (enhancement):
  a tier guard violation from a Webster batch surfaces only at the landing gate.
  The guard's restriction to the landing gates is deliberate, and the issue says so.
  From `webster-master.md` and `11-fabric-lock-backstop.md`.

## Dropped as the task's own code or plan

- The possible hole in cards 9 and 10 for a run halted at the fix review limit (`webster-master.md`).
- The out-of-date doc comment on `Finalize.Call` (`webster-master.md`).
- Card 11 asking for a mark file path that no targeted package exports (`11-fabric-lock-backstop.md`).
