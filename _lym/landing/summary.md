# Wake the orch at once when a task with land_notice on lands

The shipped default of `beam.orch_wake_batched` changes from `landing,lym-settle` to `lym-settle`.
With the old default, the landing notice of a task with `beam.land_notice` on waited for the next `[dobby report]`,
so an orch holding other work on that landing could learn of it long after it happened.
With the new default the notice wakes the orch at once.

`landing` stays a batchable class.
A worktree whose own `beam.yaml` lists it in `orch_wake_batched` still gets the notice in the batched report,
so a hub that wrote the old value there has to drop `landing` to get the wake.

The orch role text, `docs/overview.md`, the comments on both keys in the config template
and the fixed notice line about the defaults at `halts` in `internal/dobbyengine/autonomyfold.go` say the same.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
