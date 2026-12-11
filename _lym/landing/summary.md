# Drop the stub Friction-Reflect row from every loom recipe

The `Friction-Reflect` row was a stub: its producer returned Done at once and spawned no agent.
It stayed as the sole terminal after `Finalize` only because row names are durable on-disk identities.
This change removes it, so `Finalize` is the sole terminal of every loom recipe.

## What changes

- `arras`, `tapestry`, `darn`, `hardener` and `sampler` recipes: `Finalize` has an empty `on_done` and is the only entry in `terminals`.
  The recipe header comments no longer mention the row.
- `loomshed`: `NameFrictionReflect`, `NewFrictionReflect` and the row's `InterruptPolicies` entry are gone.
- `shedrecipe`: the `FrictionReflect` registry row and its constructor `frictionReflectEntry` are gone.
- `reportengine`: the timing-span maps keep the row under a report-local `legacyFrictionReflectRow`, counted as publish-finalize.
  Histories of runs that landed before this change still name the row, and this keeps their last stretch in a phase.
  It mirrors `legacyImplementerRow`.
- Tests that named the row are updated, and `frictionreflect_test.go` in `loomrecipe` and `loomshed` is deleted with the producer.
- `docs/overview.md`, its diagram and the `loomcli` help and doc text drop the row.

## Pre-push check follows the run state

The pre-push check used to skip whenever the run's current producer was `Finalize`.
With `Finalize` now the last row, a finished run's status still names `Finalize`, so that rule would skip the check after the run ended.
`skipsCheck` in `internal/loomcli/prepush.go` now skips only while the producer is `Finalize` and the run's state is not `StateDone`.
Its `currentProducer` callback also returns the status state, and `prepush_test.go` gains a `DoneAtFinalize` case.

## Resume behaviour

- A status at `Finalize` resumes to its end under the new recipes.
- A status that still names `Friction-Reflect` no longer resumes, since no recipe holds the row.
- The change was not checked against hubs on other machines.
  A run stranded at `Friction-Reflect` there is the one case left.

## To check by hand

- Confirm no other machine's hub holds a run whose status names `Friction-Reflect`, or `Finalize` with it next.

## Merge danger

**Door:** two-way
**Blast radius:** loom
