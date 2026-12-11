# Turn loom's Friction-Reflect row into a stub that reflects nothing

A loom run no longer reflects its friction notes when it ends.
The `Friction-Reflect` row keeps its name, its engine name `FrictionReflect` and its place in every loom recipe (arras, tapestry through arras, darn, hardener, sampler) as the sole terminal after `Finalize`.
Its producer now returns Done at once and spawns no agent, so the run's agent work ends at `Finalize`.

The row stays because row names are durable on-disk identities and shed has no rename or alias for a row.
A status standing at `Friction-Reflect`, or at `Finalize` with it next, resumes to its end through the stub once its driver runs the new code.

## What changes

- `loomshed.NewFrictionReflect(name)` takes no closure and returns the stub producer; shedrecipe's `FrictionReflect` entry reads no `Env` field, and `Env.ReflectFriction` is gone.
- loomcli's reflection closure (`run.go`), the `reflectionShuttle` and `rowFrictionStatus` fields and their wiring go.
  The step envelope's `friction` key now reports `skipped` for every run, `done` included (`loomPostRun`, `loomAfterStep`).
  Halt notes are written as before; they stay in the run's friction directory among its records.
- `frictionengine.Reflect` and `archiveCovered` go, with the helpers, the `Clock` seam, the `ArchivePrefix` and `Clock` fields and the `Report` type that only they used.
  frictionengine keeps the `Shuttle` seam, `Deps`, `buildReflectionSpec`, `RenderReflectionPrompt`, the status constants and the reflection stencil, for a reflection that runs outside the loom run.
- `loomengine.LoomFrictionLock` and `LoomFrictionArchivePrefix` go.
  `LoomFrictionArchivesRelPattern` and `IsLoomFrictionArchive` stay, since archives written by earlier runs remain in run records.
- Recipe comments, package docs and `docs/overview.md` describe the stub.

## Design decisions

- The stub keeps the producers' entry check, so a cancelled context still returns an error instead of Done.
- `internal/loomengine/friction_test.go` keeps its assertions on the durable and friction directory accessors and the archive-name check, and drops only those on the removed accessors.
- `buildReflectionSpec`, `RenderReflectionPrompt` and `renderNoteList` have no production caller until the later reflection lands.
  They take temporary entries in the test-only code guard's allowlist, naming the part that adds the caller, and the guard's comment no longer limits that kind of entry to the farm parts.
- `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml` is a pinned copy of an older recipe and keeps its old comments.
- `PATTERN-run-records`' rule that no note is archived before a reflection covers it still holds, since nothing archives a note now, so `PATTERN.md` is unchanged.

## Tests

- `TestFrictionReflect_StubEndsTheRun` (loomrecipe) drives the tapestry recipe from a `Finalize` that reports Done through `Friction-Reflect` to a done status, and resumes a status whose current row is `Friction-Reflect` to its end; in both, the fake shuttle records no spawn.
  The pause-during-`Finalize` and done-at-`Finalize` short-circuit tests keep running over the stub.
- `TestFrictionReflect_Call` (loomshed) covers the stub's Done and its cancelled-context error.
- The halt tests gain a `Done` row in `loomAfterStep` and `loomPostRun`, each reporting `skipped` with no note written.
- The tests of the removed reflection, lock and archive go: loomcli's reflection tests, frictionengine's `Reflect` tests and the lock's path rule entry.

## Merge danger

**Door:** two-way
**Blast radius:** loom
