# Turn loom's Friction-Reflect row into a stub that reflects nothing

`friction-reflect-stub` · Task · enhancement, loom, friction, shed, docs · starting · Worktree-Create

Decision record: [Sketch](decision-friction-reflect-stub.md)

Depends on: [`friction-handoff-close-window`](design-friction-handoff-close-window.md)

Filed from the Sketch `close-window-after-run-shed`.

Takes: D1 whole. The `Friction-Reflect` row keeps its name and engine name `FrictionReflect` in every loom recipe (contracts/recipes arras, tapestry, darn, hardener, sampler), the sole terminal after `Finalize`, with its recipe comments reworded. `loomshed.NewFrictionReflect` (internal/loomshed/frictionreflect.go) returns Done at once and spawns no agent, taking no closure; `ReflectFriction` leaves shedrecipe's Env. loomcli's reflection closure (internal/loomcli/run.go), its `reflectionShuttle` and `rowFrictionStatus` fields and wiring, the call of `frictionengine.Reflect`, `frictionengine.Reflect` and `archiveCovered` with the `Deps` only they read, `loomengine.LoomFrictionLock` and `LoomFrictionArchivePrefix` go, with their tests (loomcli/friction_test.go but `TestEnsureFrictionDirAfterSeed`, loomengine/friction_test.go, cmd/lym/pathrules_test.go's lock entry). frictionengine keeps its status constants, `buildReflectionSpec`, `RenderReflectionPrompt` and the stencil for the dobby part. The step envelope's `friction` key reports `skipped` for every run (internal/loomcli/arm.go `loomPostRun`, halt.go). The run files the board note asking to drop the stub row once no run whose status names `Friction-Reflect` can remain in any hub. docs/overview.md's lines on the per-run reflection that this change makes stale are reworded to the stub.
Delivers: A loom run whose agent work ends at `Finalize`, walking `Friction-Reflect` as a stub with no agent, and a status standing at `Friction-Reflect` resuming to its end through the stub; the board note on dropping the stub row.
Exports: No new symbol, field or flag: the stub producer replaces the reflecting one under the same constructor, called by shedrecipe's engine builder in this part.

The part changes these packages:

- internal/loomshed (about 30 changed lines)
- internal/loomcli (about 10 changed lines)
- internal/loomengine (about 2 changed lines)
- internal/frictionengine (about 10 changed lines)
- internal/loomrecipe (about 60 changed lines)
- internal/shedrecipe (about 5 changed lines)
- internal/shuttleparity (about 5 changed lines)
- cmd/lym (about 2 changed lines)
- contracts/recipes (about 8 changed lines)
- docs (about 10 changed lines)
