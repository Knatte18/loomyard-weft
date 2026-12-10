# Drop beam.hub_max_runs: the prime's max_runs caps the hub

`drop-hub-max-runs` · Task · enhancement, dobby, config, reconcile

Depends on: [`root-driven-beam`](design-root-driven-beam.md)

## Decision (operator, 2026-12-10)

The hub keeps no value of its own beside the prime's: the prime is P0, and every beam under it inherits what it sets.
Remove `beam.hub_max_runs`.
The prime's `max_runs` caps the runs of the whole hub on its machine, the runs of every beam under it included;
a beam's own `max_runs` can only narrow that within the beam.

Move a `hub_max_runs` a layer still holds into the prime's `max_runs` where the prime leaves it unset, then drop it,
as `0ea9c2bf6` did for the per-task beam keys, with a `[reconcile notice]` line.
Remove every other hub-wide beam key that duplicates a prime value the same way.
Update the docs, the status views and the tests that name `hub_max_runs`.

## Seen

The loomyard prime held `max_runs: 3` in its local layer while the hub file said 6 and the machine layer held `hub_max_runs: 6`.
Setting the run cap took three layers to find.
