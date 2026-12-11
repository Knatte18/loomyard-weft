# Turn loom's Friction-Reflect row into a stub that reflects nothing

A loom run no longer reflects on its friction notes after `Finalize`.
The `Friction-Reflect` row stays in every loom recipe: arras, darn, hardener and sampler, and tapestry, which runs the arras rows through to it,
still the sole terminal after `Finalize` and still under engine name `FrictionReflect`,
but its producer now returns Done at once and spawns no agent.
A run's agent work therefore ends at `Finalize`.

The row stays rather than going because row names are durable on-disk identities, and shed has no row rename or alias.
A status naming a removed row would have nothing to resume on.
With the stub, a status standing at `Friction-Reflect`, or at `Finalize` with it next, resumes to the run's end through it.
Dropping the row is left to a follow-up, once no run whose status names `Friction-Reflect` can remain in any hub.

## What changes

- `loomshed.NewFrictionReflect` takes only the row name, returns the producer with no error, and its `Call` reports Done after the entry check.
  `shedrecipe`'s `frictionReflectEntry` reads no `Env` field, and `Env.ReflectFriction` is gone.
- `loomcli` loses the reflection closure in `run.go`, the `reflectionShuttle` and `rowFrictionStatus` fields and their wiring.
  `loomPostRun` (`arm.go`) and `loomAfterStep` (`halt.go`) report the envelope's `friction` key as `skipped` on every outcome.
  A `blocked` or `failed` halt still writes its halt note, which now stays in the friction directory among the run's records.
- `frictionengine.Reflect`, `archiveCovered`, `Report`, `Clock` and the `Deps` fields only they read (`ArchivePrefix`, `Clock`) are deleted with their tests.
  The package keeps its status constants, `buildReflectionSpec`, `RenderReflectionPrompt` and the reflection stencil for a later reflection run outside loom.
  Those functions now have no production caller, so `cmd/lym/testonlycode_linux_test.go` allows them, naming `dobby-friction-reflection` as the part that adds the caller.
- `loomengine.LoomFrictionLock` and `LoomFrictionArchivePrefix` are deleted, with the lock's entry in `cmd/lym/pathrules_test.go`.
- `TestBuildReflectionSpec_SkillsAndParentDirective` moves out of the deleted `reflect_test.go` into a new `internal/frictionengine/spec_test.go`,
  and is extended with the Spec shape and note-list assertions that the deleted tests used to make through `Reflect`.
- Recipe comments, `docs/overview.md`, the shed driver stencil, `preflight`'s friction-directory comment and `loomshed`'s interrupt policy comment are reworded to the stub.
  Earlier reflections' timestamped archive directories stay where they are; nothing new is archived.

`internal/loomrecipe`'s `TestFrictionReflect_StubEndsTheRun` drives a run from `Finalize` Done through the stub to its end, and resumes a status whose current row is `Friction-Reflect` to its end, with no agent spawned.

## Check by hand

- `internal/frictionengine/spec_test.go`: confirm the Spec shape assertions lost with `reflect_test.go` (model, run settings, output file, friction directory and note list in the prompt) are all covered by `TestBuildReflectionSpec_SkillsAndParentDirective`.
- `docs/overview.md`: confirm no line still describes a per-run reflection, archive or lock as live, beyond the frictionengine, selfreport, retro, halt, friction-note and envelope lines this change rewords.

## Deploy risks

- A run whose old-binary reflection was live, or was killed after filing, when the new binary lands keeps its filed notes live.
  The run's `Land` (`internal/battenshed/landfriction.go`) then copies those notes on, so they can be filed a second time, once.
- An old-binary batten pass that walks into `Land` after its child ran the stub hands no notes on; they stay only in the run's records archive.

## Merge danger

**Door:** two-way
**Blast radius:** loom
