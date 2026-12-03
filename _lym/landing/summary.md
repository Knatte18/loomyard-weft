# Remove a checked-out pair's own branches, keep others' landings

## Removal after a checkout

`fabric remove` read the pair's branches from the branch checked out at removal.
After `fabric checkout` onto a colleague's branch it deleted only that branch and its records branch,
and left the slug's own code branch and its records branch behind, locally and on origin.

The removal now reads the slug's own branch too, when the checked-out branch belongs to another slug.
After the usual teardown it archives the slug's own records tip, unless the removal's own archive already took that tip.
It then deletes the slug's own local records and code branches.
The code branch goes through the same destructive gate as the task branch, so unlanded work keeps it and the result names why.
The remote job gains a follow-up job, `TeardownJob.Then`, which the teardown child runs under the same lock after the main job succeeds.
It deletes the slug's own records and code branches on origin.
The checked-out branch is still deleted locally, as before, and never on origin: a colleague's pull-request branch stays.
`RemoveResult` reports `own_branch`, `own_branch_kept_reason` and four new steps:
`own_sibling_branch`, `own_task_branch`, `own_sibling_branch_on_origin` and `own_task_branch_on_origin`.

## A landing reset off the parent branch

A hand-over resets the checked-out parent branch to its upstream when every commit beyond the upstream is the pair's own.
It counted as its own every commit the pair's tip held beyond the upstream.
A pair that had merged its parent in therefore held another run's unpushed landing commit,
counted it as its own, and reset the parent off it.
The hand-over now reads the parent's first-parent commits beyond the upstream.
It leaves the branch alone when one of them carries a landing trailer naming another run.

The logs do not show which process reset the parent, so this is the confirmed path, not a proven match to the one incident.
The run pusher's other reset path checks that the parent is ahead of origin by the dropped landing alone, immediately before it resets.
It takes no lock between that check and the reset, so a landing made in that gap would still be lost.
That path is left as it was.

## One repository handle per run listing

A new `fabricengine.RepoHandles` holds one repository handle per directory and is safe for concurrent use.
These functions now take it as their first argument and open their repositories through it:
`OriginParentHoldsTaskWork`, `ParentHoldsTaskWork`, `OriginRunStatus`, `OriginRunRecordsFile`, `OriginCodeTip` and `FetchedTaskBranchOnOrigin`.
`NewRunListing` makes one set for the whole listing, so each repository's objects are opened and indexed once for all its runs.
A single `ReadRun` and every other caller pass a fresh set, which behaves as before.

No improvement is shown.
Three calls of `lym beam status -vv`, run from the prime under `/usr/bin/time -v`, gave these figures; all exited 0.
The before calls used the installed binary, and the after calls a build of this branch.

| Call | User CPU | Sys CPU | CPU total | Wall | Max RSS | Load average (1, 5, 15 min) |
|---|---|---|---|---|---|---|
| Before 1 | 0.64 s | 0.38 s | 1.02 s | 0.97 s | 118716 KB | 16.59 22.99 29.87 |
| Before 2 | 0.72 s | 0.44 s | 1.16 s | 1.14 s | 116872 KB | 16.59 22.99 29.87 |
| Before 3 | 0.83 s | 0.45 s | 1.28 s | 1.50 s | 121916 KB | 16.59 22.99 29.87 |
| After 1 | 0.85 s | 0.47 s | 1.32 s | 1.40 s | 118780 KB | 34.15 25.65 28.43 |
| After 2 | 0.78 s | 0.45 s | 1.23 s | 1.22 s | 120072 KB | 33.74 25.71 28.43 |
| After 3 | 0.74 s | 0.40 s | 1.14 s | 1.16 s | 120788 KB | 33.74 25.71 28.43 |

The two sets overlap, and the after calls ran at about twice the load, so they neither show nor rule out a saving.
`/usr/bin/time` counts this process alone and not the git processes it starts.

## Tests

- `TestRemoval` gains rows for a pair standing on a colleague's branch:
  the own records tip is tagged and both own branches deleted, and a tip the removal's own archive took is not tagged twice.
  The job comparison is now `reflect.DeepEqual`, since the job holds a pointer.
- `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown` gains `AfterACheckoutOfAColleaguesBranch`.
  It removes a pair with remote after a checkout and checks that the slug's own branches are gone on both sides,
  and that the colleague's branch stands on origin.
- `TestHandOverFlows` gains a row in which the pair's tip holds another run's landing, and the parent is left alone.
- `TestOtherRunLandings` covers the new trailer read.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
