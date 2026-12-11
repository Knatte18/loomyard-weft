# Carry a Finalize pass over inert-only parent moves

When the parent branch moved by inert files alone, a Finalize `--gate` call ran every tier again.
It took no carry over inert-only history, so a landing on a docs-only move paid the full tier time again.

Now a Finalize call carries a whole tier over a diff that changes only files matching `gate.inert_paths`.
It does so only from an ancestor entry that a run passed on the ancestor's own tree (`ran_on_tree`).
A source change, or an entry that an earlier carry wrote, still makes the tier run.
On its own tree, Finalize still reuses only a pass of that tree, or of a tree that formatting alone turned into it.

Closes #444

## Changes

- `internal/gatecore/green.go`: `CarriesOverInert` no longer refuses a Finalize call, and `InertCarryFacts.ExactTreeOnly` is removed.
- `internal/gatecli/green.go`: `newestWholeAncestor` takes a `ranOnTreeOnly` argument that skips entries a carry wrote.
  `carriesOverInert` passes `exactTreeOnly` as that argument, so Finalize's base is always a pass a run made.
- `internal/gatecli/scope.go`: the diff-base lookup passes `false`, so it is unchanged.
- `docs/dotnet-hub.md` and `internal/gatecli/doc.go` describe the new carry rule and drop the claim that Finalize takes no inert carry.
  The dotnet doc now says Finalize carries Parent-Align's whole run over inert-only changes as well as over no commit.

## Design decisions

- The inert carry writes a whole entry for the tree it lands on, which the record does not mark `ran_on_tree`.
  Restricting Finalize's base to `ran_on_tree` entries keeps it from carrying over such an entry.
  A chain of inert moves therefore cannot extend a pass past the last tree a run passed.
- Issue #444 also asks that the parent branch hold still while Finalize's gate runs.
  This change adds no code for that and relies on the parent lock and landing queue as they stand;
  the diff does not touch them, so confirm that claim against that code.
  The lock-free pre-verify is left lock-free, so it still reruns when the parent moves by a non-inert change.

## Tests

- `TestGreenRunSubtract_InertCarry` covers these cases:
  Finalize carries a run-passed ancestor over an inert file;
  Finalize runs over an entry a carry wrote;
  another gate key carries an entry a carry wrote;
  Finalize runs over a source file.
- The `TestCarriesOverInert` case for a call on its own tree is removed, since the fact is gone.

## To check by hand

- Nothing here was run against a real parent move; confirm on a hub with `inert_paths` that a docs-only parent move no longer restarts Finalize's tiers.
- `docs/dotnet-hub.md`: the `inert_paths` example may be stale; check it against the lists hubs use.
- `internal/gatecore`: check that the remaining `ExactTreeOnly` comments and docs name what the flag now does.
- Check in the parent lock and landing queue code that a sibling cannot land while a locked Finalize gate runs.
- Limit: the lock-free pre-verify still reruns over a non-inert parent move.

## Merge danger

**Door:** two-way
**Blast radius:** gate
