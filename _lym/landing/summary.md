# Name a beam's unlisted orch strand by its own slugged name

When reed lists no orch strand, a bring-up addresses the strand by a fixed name for its creel withdraw and release steps.
That name was built from the hub's shortname and the orch role alone, `<shortname>:orch`, so a beam's bring-up withdrew and released steps queued for the prime's orch.
`OrchStrandOf` already answers `<shortname>:<slug>:orch` for a beam, so the two lookups disagreed.

`orchReceiver` in `internal/orchcli/start.go` now takes an unlisted strand's name from `orchroute.FixedStrandName`.
That function forms `<shortname>:orch` for the prime and `<shortname>:<slug>:orch` for a beam,
so both lookups agree and a beam's bring-up acts on its own strand.
A listed strand still goes by the name reed lists, and the `orchStrandFullName` helper is gone.

## Design decisions

- `orchCLI` gains a `fixedOrchStrandName` seam, which `wireCLI` sets to `orchroute.FixedStrandName` over the worktree's location.
  `FixedStrandName` tells the prime from a beam through the git worktree list.
  The untagged start harness runs over a synthetic location with no repository, so it sets the seam to the prime's `tst:orch`.
- A hub with no shortname record still fails the bring-up before any withdraw round.
  The error and its way forward, `lym fabric shortname <shortname>`, now come from `FixedStrandName`.
  It no longer adds "then run `lym beam start` again".
  The untagged refusal row now seeds the seam's error,
  since the synthetic location cannot reach `FixedStrandName`.

## Tests

`TestOrchInBeam`'s bring-up row now asserts the creel calls of a beam whose orch strand reed does not list:
two withdraws and one release, each on `tst:b:orch`.
On the old code these calls named `tst:orch`.

## Merge danger

**Door:** two-way
**Blast radius:** orchcli
