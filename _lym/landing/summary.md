# Let a run session set a task's profile on a sandbox hub

A run session can now set the profile of a task on a hub that its own hub lists in `creel.sandbox_hubs`,
when it creates the task and on a later upsert.
Before this change the board refused it, so trial tasks filed from a run ran on the default profile
unless someone else set one on each.

On its own hub and on any hub not listed, a run session still sets no profile.

## Design points

- The permit covers a change of `profile` alone.
  A write that also changes `run_settings` or `account` is refused as before.
- A profile with any block that sets `beam.autonomy` is refused on a sandbox hub too,
  since that key decides which of the run's steps go to the operator.
- Only the profile being set is checked for `beam.autonomy`.
  A run session on an owning hub may therefore replace or clear a stored profile that sets it.
- A session under the orch role does not take the new path: it is still judged by the beam rule.
- `boardengine.Board` gains `SandboxOwnerRun`, which exposes the report that already lifts the task-creation refusal,
  so that `boardcli` can apply it to the profile guard.

## Merge danger

**Door:** two-way
**Blast radius:** board
