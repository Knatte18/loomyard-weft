# Drop the pawl blocks and default from the starting run profiles

A pawl run's rows are Preflight, Record-Write, Beam-Up, Beam-Await, Finalize and Beam-Down, with no review round.
The `loom.code` bounds that every starting profile set for pawl were never read,
yet the board README's Settings line and `lym board profiles` listed pawl as a recipe a profile acts on.

## What changes

- `internal/runprofile/template.yaml` loses `defaults.pawl` and the `pawl` block of `speed`, `light`, `solid` and `wide`.
  A freshly seeded hub, and the defaults line rendered from it, no longer name pawl.
- On an existing hub the reconcile drops each pawl block a profile still holds as shipped, as it did for arras.
  A hub that tuned its `defaults` entry would keep `defaults.pawl: light` while `light` loses its pawl block,
  and the file would then refuse to load.
  A new one-time reinterpretation, `profiles-pawl-default-dropped`, drops that default and reports it as one flagged line with a way forward.
  It shares its rewrite with the arras default's, now `dropUncoveredDefault`, taking the recipe as an argument;
  the arras rewrite's behavior and messages are unchanged.
  It is registered after the arras one and before the jacquard blocks' carry, so that carry still runs last.
- A pawl block or default the hub set itself stays, as every operator value does.

## Design decisions

- Only the default is rewritten, never a pawl block.
  A block the operator wrote may hold keys of other modules that a beam's pair reads after Seed-Child, so dropping it could change a run.
- A beam project entry naming a profile in its own `profile` field now fails at Seed-Child when that profile holds no pawl block,
  with the existing refusal that names the ways forward: another profile, or adding the block.
  An entry naming no profile runs on the hub's own config, which is what the dropped block amounted to.

## Tests

- `TestTemplateLadder` pins that no starting profile holds a pawl block and that pawl has no default.
- `TestReconcileHubWideAt_ProfilesStillLoadAfterARecipesBlocksDrop` gains pawl rows beside the arras ones:
  a repointed default at a profile left as shipped is dropped, and one naming a profile whose pawl block the operator edited stays.
- The registry order test and the `TestLoad` and `lym board profiles` default expectations drop pawl.

## Merge danger

**Door:** one-way
**Blast radius:** profiles
