# LOOM notice on a beam's own per-worktree config keys is noise

`loom-notice-beam-own-config-keys` · Task · enhancement, loom, config, pawl · running · Code-Burler-Review

Imported from [issue #427](https://github.com/Knatte18/loomyard/issues/427).

## Seen

LOOM mails the parent orch about a beam's own branch while the beam is still at Beam-Await:

```
loom: task branch "hanf/tick-speedups" changed per-worktree config keys since it forked from "main":
src/csharp/NORCE.Models/_lym/config/beam.yaml (module beam):
beam.pull_request: base absent, tip trail, parent absent;
beam.window_placement: base absent, tip same, parent absent;
landing does not carry them to the parent branch, so re-apply each change meant for the parent on the parent's copy of the same file
```

Both keys are the beam's own settings, absent on the base and on the parent.
They are never meant for the parent, so the notice asks for no action and only costs the orch a turn.

## Expected

No notice for per-worktree keys that belong to the beam pair itself, such as `beam.pull_request` and `beam.window_placement`,
or more generally for a key absent on both the base and the parent that only the beam's own worktree set.
