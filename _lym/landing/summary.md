# Reserve dobby's account room for the run's first session kind and model

Before a task's run starts, dobby asks the Claude account keeper to admit and reserve one session.
That reservation carried an empty kind and model, because nothing worked out which session a run starts with before the run existed.
The forecast therefore rated the reserved session by the account's own measured burn instead of by the session the run actually starts with.
The reservation now carries the row name and model of the run's first agent session.

## What changes

- `loomrecipe.FirstSessionOf(recipe, discussed, setting)` walks a recipe's expanded rows from its first row, as a run routes them.
  - A row whose block gate or entry gate does not hold goes to its skip target, falling back to its `on_done`.
  - A row that starts without a session goes to its `on_done`.
  - The walk returns the first writer row and the setting that holds that row's model-spec.
  - Gates are evaluated with the real gate builders (`shedbuild.RowEntryGate`, `shedrecipe.LookupBlockGate`) over the given setting lookup.
    The undiscussed block gate is answered from the board entry's `discussed` flag.
  - It finds no session when the walk reaches a row whose sessions no single setting names, such as the hardener's opening review.
- `shedrecipe` holds two tables that the walk reads:
  - `StartsWithoutSession`: Preflight, Record-Write, Record-Seed, Ahead-Check, Dependency-Await, Drift-Baseline and Drift-Await.
  - `SessionModelKey`: Darn-Write, Discussion-Write, Plan-Write, Parts-Write, Raddle-Write and Drift-Expect, each mapped to its model-spec setting.
  - The registry now uses named constants for the engine names that these tables also use.
- `darnengine.WriterModel`, `driftengine.ExpectModel` and `loomengine.{Discussion,Plan,Parts,Raddle}Model` export those settings as `shuttleengine.ModelKey` values.
  The loom tables that spelled the same keys inline now use them.
- `AdmitTaskStart` reads the board entry's recipe through `boardRecipe` and its `discussed` flag, and reads the settings in the prime's config layers.
  It resolves the model-spec through the model registry and passes the row name and model to `ReserveAccount`.
  A darn task with default settings now reserves `Darn-Write` on `opus`.
- `docs/reference/claude-accounts.md` and the package docs of `shedrecipe` and `loomrecipe` describe the new behaviour.

## Design decisions

- The reader resolves settings from the prime's layers, because the task's worktree does not exist when dobby admits the start.
  A task's own run settings, which live in that worktree's local layer, therefore do not count.
  Turning on drift for one task alone is one example.
- Ahead-Check counts as a row that starts without a session.
  It launches a check session only while a dependency is unlanded and its plan approved, and treating it otherwise would cost every jacquard run its writer's rating.
- When the walk is unsure, it reserves with no kind and model rather than guessing, and the admission rates by the account's own measurements as before.
  A model-spec that does not parse or resolve fails the admission with an error naming its setting.
  The run itself would halt on the same setting at its first writer row.
- A run whose driver is the LLM driver launches its driver session before any row, and that session takes the reservation.
  This is not modelled, because the template's driver kind is `go`.
- The reservation is still removed at the launch's first status line call that carries activity, as the code already does.
  `docs/reference/claude-accounts.md` and the `claudeengine` package doc already say so, so no repository file changes for it.

## Tests

- `TestFirstSessionOf` (tier0, `internal/loomrecipe`) covers these cases over real config layers:
  - darn, with drift off and on;
  - tapestry, undiscussed and discussed;
  - raddle;
  - the hardener and a beam, where it finds no session.
- `TestAdmitTaskStart_ReservesTheFirstSessionsKindAndModel` (tier1, `internal/battencli`) admits a darn task on a hubforge hub and reads the session ledger.
  It expects the reservation to carry `Darn-Write` and `opus`.
  On the base the reservation's kind and model are empty, so the test fails there.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
