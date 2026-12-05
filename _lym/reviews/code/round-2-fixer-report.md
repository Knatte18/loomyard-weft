---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The review proposed reading landings by calling DobbyLandings once per beam geometry, or finding a read across parents. I added battencli.MachineLandings, which lists the prime's batten runs under any parent in one read, and a per-beam loop was not needed. The mark is kept in a seen set (CacheTrim.SeenLandings) beside the landing count, not set from the count's fresh slugs, because the count's slugs come from the dobby's own parent alone."
---

## Changes

- `internal/battencli/dobbyreads.go`: `MachineLandings` reads every batten run of the prime whatever its parent, and `DobbyLandings` shares its history filter through `landedSlugs`.
- `internal/dobbyengine/loop.go`: new `Deps.MachineLandings` seam, wired on the prime's dobby in `internal/beamcli/dobbydeps.go` through `machineLandings` and a new `thisMachineNames` helper.
- `internal/dobbyengine/cachetrim.go`, `tidy.go`: `countLandings` marks `CacheTrim.LandedSince` from `markMachineLandings`, which weighs the machine's landings against `CacheTrim.SeenLandings`; the first read of a record only records them. The trim start keeps `SeenLandings`.
  The landing count, the tidy list and the description records stay fed by `Landings` alone.
- `internal/dobbyengine/doc.go`, `docs/overview.md`: the build cache trim text says a landing into any beam on the machine counts.
- `internal/battencli/cli.go`: the reads comment names the group instead of listing three reads.
- Tests: `TestTrimBuildCache` rows now list the landing only through the machine-wide seam and assert that the seen set survives a trim start; `TestDobbyLandings_CountsOnlyThisMachine` also pins that `MachineLandings` lists runs a beam's geometry does not.

Red-checks:
- `TestTrimBuildCache`: with the trim start dropping `SeenLandings`, the `StartedSevenHoursAgoWithALandingSince` row failed on the seen-set assertion.
- `TestDobbyLandings_CountsOnlyThisMachine` (tier1): with `MachineLandings` narrowed to one parent, it failed with `MachineLandings([m1 m0]) = []`.
Both were restored, and `git diff` showed only intended changes.

Gate: `lym gate test ./internal/dobbyengine ./internal/battencli` passed at tier0 before the self-check; the tier1 test above passed with the fix in place. `go vet` of the three packages is clean, and the comment lint is clean.

## Self-check

- fix-consistency, LOW: `internal/battencli/cli.go` listed three reads and left `MachineLandings` out. Fixed with my own change: the comment now names the group.
- fix-affected-set, LOW: no test reached `MachineLandings`' any-parent read. Fixed: the tier1 row above.
- fix-code-correctness, LOW: a run that drops out of one read comes back as a fresh landing and marks a trim early. Disputed, every fix worse.
- fix-proposal, LOW 1: the same case as the correctness finding. Merged, disputed.
- fix-proposal, LOW 2: a record already baselined by an earlier commit of this branch marks one extra trim on its first read. Disputed, every fix worse.
- Every lens returned a report.

## Disputed

- Ground `every fix worse`, the seen set dropping a run for a tick, and a record baselined before `SeenLandings` existed (fork findings, not review findings).
  Keeping vanished slugs in the seen set grows the state record by one slug per landing with no way to prune it, and a flag for the earlier record needs a new state field for a state no released build wrote.
  The cost of both is one extra trim, which removes only entries unused for a day.
  Evidence: `internal/dobbyengine/cachetrim.go:35` (`markMachineLandings` rebuilds the set from the read) and `internal/battencli/dobbyreads.go:93` (`battenRunsWhere` leaves out an unreadable run with a Warn).

## Deferred

None.

## Rulings

None.
