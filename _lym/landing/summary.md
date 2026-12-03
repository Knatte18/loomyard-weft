# Remove all of a pair's own branches and keep other runs' landings

`fabric remove` now removes a pair's own slug branches after a checkout,
a hand-over no longer resets another run's landing off the parent branch,
and a run listing shares one set of repository handles across its origin and parent-branch reads.

Closes #333

## `fabric remove` after `fabric checkout`

Removal read the pair's branches from whatever was checked out, so after a checkout it never touched the slug's own.
Such a pair now also has:

- the tip of the slug's own records branch tagged for the archive before anything is removed, where the removal archives;
- the slug's own local records and code branches deleted, the code branch through the same gate as any task branch;
- with `--remote`, a follow-up teardown job (`TeardownJob.Then`) that handles the slug's own branches on origin.

The code branch the pair stood on is deleted locally under the usual gate and never on origin,
so a colleague's branch stays there.
Its records branch goes as any pair's does.

The result gains `own_branch`, `own_branch_kept_reason`, `own_sibling_branch_kept_reason` and new `steps` values.
`TeardownJob` gains `then`, and `PendingTeardown` gains `then_weft_tip`, so the way forward pushes both archive tags.

The checked-out branch counts as the slug's own when it is one of the slug's pair names,
or when no pair name has a local branch and it ends in the slug under another prefix.
One known limit: a pair made under an earlier prefix, beside a leftover local branch under a current pair name,
reads as checked out on someone else's branch.
Its code branch still goes through the unlanded-work gate, and is not deleted on origin.

## Keeping another run's landing on the parent

A hand-over reset the checked-out parent branch to its upstream when every commit beyond it counted as the pair's own.
A pair that had merged its parent in therefore counted another run's unpushed landing as its own.
The parent is now left alone when a first-parent commit beyond the upstream carries another run's landing trailer.

The pusher's reset past a dropped landing is tightened too.
`ResetParentToOrigin` takes the head the commits were judged at and refuses a branch that has moved since.
`runpusher` runs it under the branch's parent lock.
It makes one attempt at the lock and never waits:
a busy lock records the push as held back, and a later pass judges the reset again.

## One repository handle per run listing

`fabricengine.RepoHandles` is a concurrency-safe set of repository handles, one per directory.
`ParentHoldsTaskWork`, `OriginParentHoldsTaskWork`, `OriginRunStatus`, `OriginRunRecordsFile`,
`OriginCodeTip` and `FetchedTaskBranchOnOrigin` now take the set; other callers pass a fresh one.
`NewRunListing` creates one set and passes it to these reads, the park mark read from origin included,
so they open each repository once for all the runs instead of once per read.
The listing's other git reads, such as `HeadContains` and `CommittedParkMark`, still open their own.

## To check by hand

- No valid before-and-after figure of a run listing was taken, neither CPU-seconds nor git process count.
  `lym beam status -vv` was traced three times with the installed `lym`, built from `main` at `7c522b881`,
  and three times with a build of this branch at `c425ab716`.
  Each call started no git process and read no run:
  with the prime's dobby live, the command reads the run list the dobby last wrote.
  These calls therefore do not measure the change and show no improvement.
  Measure a call that does read runs, on a hub with runs, with a binary from before the change and one from after,
  taking CPU-seconds, git process count and machine load per call,
  as `docs/research/hub-services-cpu-profile.md` took the first two.
- Which process made the reset that removed a landing from `main` on 2026-11-30 is not established.
  The hand-over and pusher changes close ways a reset could drop a landing, but neither is proven to match that incident,
  so watch for a recurrence.

## Merge danger

**Door:** one-way
**Blast radius:** fabric
