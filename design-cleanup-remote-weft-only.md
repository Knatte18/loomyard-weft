# fabric cleanup --remote never lists a weft branch that exists on origin alone

`cleanup-remote-weft-only` · Note · bug, fabric

Imported from [issue #471](https://github.com/Knatte18/loomyard/issues/471).

## What happened

`lym fabric cleanup --remote` reported no weft leftovers, while the weft origin still held three `<branch>-weft` branches
whose pairs were gone from the hub:

- one of a task that landed weeks earlier, whose task branch was deleted on the warp origin;
- one of a cancelled run;
- one of a pair removed after its review was done.

None of them had a local branch in the hub's weft repository any more.
The first two had a local archive tag `archive/<slug>/*` covering the branch's tip; I did not check the third before removing it.

The dry run printed only the protected primary branch in `entries`, and its `warp_entries` did not mention the weft branches either.
They were found by reading `git ls-remote --heads` on the weft origin by hand.

## Cause, read in the code at 8b174ba86

`readCleanup` in `internal/fabricengine/cleanup.go` takes its branches from `listWeftBranches`, the local weft branches.
A weft branch that exists on origin alone is never enumerated, so `--remote` can only delete a remote copy of a branch that is also local.
`readRemoteWarp` in `cleanupremotewarp.go` does read the weft origin's branches, as `RecordsBranches`,
but uses them only to decide which warp branches are fabric-managed.

## Expected

With `--remote`, cleanup also lists a weft branch on origin that has no local branch, no live pair and no run another machine owns.
The dry run names it, and `--apply --remote` archives its tip and deletes it, leased on the observed tip as the other remote deletes are.

## Workaround

`lym fabric remove <slug> --remote` works on a pair that is already gone and deletes the weft branch on origin.
It needs the slug, which is what cleanup does not show.

## Not known

Why the weft branch of the landed task stayed on origin when its task branch was deleted.
The logs from that day are past retention.
