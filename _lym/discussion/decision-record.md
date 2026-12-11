## Goal

Turn loom's Friction-Reflect row into a stub that reflects nothing

Takes: D1 whole. The `Friction-Reflect` row keeps its name and engine name `FrictionReflect` in every loom recipe (contracts/recipes arras, tapestry, darn, hardener, sampler), the sole terminal after `Finalize`, with its recipe comments reworded. `loomshed.NewFrictionReflect` (internal/loomshed/frictionreflect.go) returns Done at once and spawns no agent, taking no closure; `ReflectFriction` leaves shedrecipe's Env. loomcli's reflection closure (internal/loomcli/run.go), its `reflectionShuttle` and `rowFrictionStatus` fields and wiring, the call of `frictionengine.Reflect`, `frictionengine.Reflect` and `archiveCovered` with the `Deps` only they read, `loomengine.LoomFrictionLock` and `LoomFrictionArchivePrefix` go, with their tests (loomcli/friction_test.go but `TestEnsureFrictionDirAfterSeed`, loomengine/friction_test.go, cmd/lym/pathrules_test.go's lock entry). frictionengine keeps its status constants, `buildReflectionSpec`, `RenderReflectionPrompt` and the stencil for the dobby part. The step envelope's `friction` key reports `skipped` for every run (internal/loomcli/arm.go `loomPostRun`, halt.go). The run files the board note asking to drop the stub row once no run whose status names `Friction-Reflect` can remain in any hub. docs/overview.md's lines on the per-run reflection that this change makes stale are reworded to the stub.
Delivers: A loom run whose agent work ends at `Finalize`, walking `Friction-Reflect` as a stub with no agent, and a status standing at `Friction-Reflect` resuming to its end through the stub; the board note on dropping the stub row.
Exports: No new symbol, field or flag: the stub producer replaces the reflecting one under the same constructor, called by shedrecipe's engine builder in this part.

## Scope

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

## Decisions

### D1 — Friction-Reflect stays as a stub row

The `Friction-Reflect` row stays in every loom recipe that has it, still the sole terminal after `Finalize`, with the same name and engine name `FrictionReflect`.
Its producer reflects nothing: it returns Done at once and spawns no agent.
`loomcli`'s reflection closure, its call of `frictionengine.Reflect`, the `loomengine.LoomFrictionLock` lock and the timestamped archive of covered notes go away.
The step envelope's `friction` key reports `skipped` for every run.
The run files a board note asking to drop the stub row once no run whose status names `Friction-Reflect` can remain in any hub.

Rationale: row names are durable on-disk identities and shed has no row rename or alias mechanism: a status naming a removed row has nothing to resume on (`internal/shedengine/status.go` tolerates missing fields but maps no row names).
A deploy gives every hub on the machine the new binary at once, so every later batten pass and loom driver runs the new code, and a run standing at `Friction-Reflect`, or at `Finalize` with it next, ends through the stub once its driver runs the new code.
A live loom Go driver and a batten pass in flight keep the old code until they exit;
an old loom driver runs the old reflection, whose clean report archives its notes, so `Land` hands none of them on;
one that fails or is killed after filing leaves its notes live, the first Open risk.
The stub costs no time, so the run's agent work still ends at `Finalize`.

## Constraints

- `Friction-Reflect`'s name and engine name stay, per D1; tests and the timing-span map that name it keep it.
- `PATTERN-run-records`' friction capture rule says no note is archived before a reflection covers it.
  The design archives nothing and deletes a note only after a reflection covered it, so the rule's background is reworded to say no note is deleted before a reflection covers it.
  The background also names the `internal/friction` function of D2 as the writer of the hub directory's copies and of the dobby's attempt-directory copies,
  so the overview line's one writer, `internal/friction`, is unchanged.
- `PATTERN-leaf-packages`: `internal/friction` imports only the standard library, `internal/logger`, `internal/stencil` and `internal/stencilstore`, which `internal/friction/leaf_enforcement_test.go` enforces.
  D2's copy function stays inside that set, so the hub friction lock stays in its callers, `battenshed`'s `Land` and the dobby step, never in `internal/friction`;
  `Land` alone polls for it, and the dobby step takes it without waiting.
- `PATTERN-lym-files` lists every run-related cache under `.lym` in its background; the hub friction directory, its record and the dobby's attempt directories join that list, per D3 and D4.
- `PATTERN-cwd-resolution`: `battenshed` stays told-geometry; the caller hands `Land` the friction and hub directory paths.

## Auto-mode assumptions

- The batch size default of 5 matches `beam.board_tidy_every`; no figure from the operator.
- `Close-Window` is on by default, because the window's overlap is the entry's seen fault.

## Open risks

- A run whose old-binary reflection was live or killed after filing when the new binary landed can have the same notes copied by its `Land` and filed twice, once.
- An old-binary batten pass that walks into `Land` after its child ran the stub hands no notes on; they stay only in the run's records archive.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - buildreflectionspec-shape-assertions-lost (class design, severity MEDIUM, open in rounds 1)
  - overview-stale-reflection-lines (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- A tier 0 test drives a loom recipe run from `Finalize` Done through `Friction-Reflect` to its end with no agent spawned, and resumes a status whose current row is `Friction-Reflect` to its end (D1).
- Review: a board note asks to drop the stub `Friction-Reflect` row (D1).
