# Add the Ahead-Check row and the board's ahead_of mark

Jacquard gains an `Ahead-Check` row between `Record-Seed` and `Drift-Baseline`.
Before any plan is written, it decides whether a run with unlanded dependencies plans ahead of them or waits,
so that no plan is written ahead and then thrown away.

This is the first part of planning ahead: the verdict is recorded, but nothing acts on it yet.
A run with a `wait` verdict continues to `Drift-Baseline` like any other,
and the board marks it with `ahead_of` the same way as an `ahead` run, so it reads `plans ahead of <slug>`.

## What the row does

- With every dependency landed, it writes no record and is Done.
- A dependency that no longer counts as planned gives `wait` at once, with no session.
  Counting as planned means a task entry with no `ahead_of` whose status names a row past its plan's approval
  (`loomrecipe.PastPlanApproval`).
- Otherwise it snapshots each unlanded dependency's decision record and top-level plan files into
  `_lym/loom/ahead/<slug>/`.
- A records branch tip that cannot be read is Stuck: `lym fabric pull` in the prime, then `lym loom resume`.
- A snapshot plan that is not approved, or does not parse, yields.
  After `tapestry.plan_ahead.snapshot_wait_min` from the first yield, the verdict is `wait`.
- Otherwise one check session (`loom-template-ahead-check`) writes `ahead` or `wait` with a reason per dependency.

The verdict goes to `_lym/loom/plan-ahead.json` with each snapshot's source tip and the reasons,
and the unlanded dependencies go to the board entry's `ahead_of`.

## Other changes

- **Board:** tasks gain `ahead_of`, shown beside the status in the At cell and the design-doc meta line.
  It reads `parked ahead of <slug>` when the status names `Ahead-Await` or `Dependency-Await`,
  and `plans ahead of <slug>` otherwise.
  No recipe has either of those rows yet.
- **Fabric:** `Topology.PairRecordsSnapshot` reads a pair's records branch at one tip:
  the local one when the pair stands on this machine, origin's otherwise.
- **Config:** `tapestry.plan_ahead.check_model` (empty takes the first entry of `tapestry.plan.reviewer_model`)
  and `tapestry.plan_ahead.snapshot_wait_min` (default 60, at least 1).
  `agents.yaml` gains the `ahead-check` role, with `scribe:prose` as its default skill.

## Design decisions

- `Board.SetAheadOf` is the only way to set `ahead_of`; an upsert naming the field is refused.
  It pulls, commits and pushes before returning, and does not go through `SetRunStatus`,
  which writes nothing when the status is unchanged.
- `ahead_of` is a run fact, not scope.
  A write that leaves an entry with no run status clears it,
  and rename, remove and prune rewrite the slugs in it.
  A replay merges it as a field.
- On re-entry, a record holding a verdict is discarded with its snapshots after `ahead_of` is cleared,
  and the check starts over.
  A record holding only the first yield's time is kept, so the wait is measured across yields.
- The plan-ahead record is read and rewritten through `internal/state`, keeping unknown keys.
  Its type already declares the park and merge marks that nothing writes yet.
  The agent-written verdict file is parsed strictly.

## Not covered here

- A goto back to `Ahead-Check` is not refused after the code branch has its own commits.
- Parking on a `wait` verdict is not built.
- A driverless run that keeps yielding is not guaranteed to be re-called until the snapshot wait passes:
  `Run-Shed` stops respawning a child after `respawnCap` respawns with no status write between them.

## To check by hand

- No test runs a live check session.
  Try the stencil against a real dependency snapshot and judge the verdict and reasons it gives.

## Merge danger

**Door:** one-way
**Blast radius:** loom
