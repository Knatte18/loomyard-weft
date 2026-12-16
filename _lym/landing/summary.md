# Cleanup --remote: list origin-only weft branches, merged PRs are landed

`lym fabric cleanup --remote` had two faults, both in the sweep of `internal/fabricengine`.

## Weft branches that only origin holds

`readCleanup` took its branches from the local weft branches, so a `<branch>-weft` branch that exists on the weft origin alone was never listed.
`--remote` could only delete the remote copy of a branch that was also local.

With `--remote`, cleanup now also lists such a branch in `entries`, marked `origin_only`.
The dry run names it.
`--apply --remote` pushes an archive tag at origin's tip and then deletes the branch, leased on the tip the sweep listed.
A branch origin moved since the listing keeps its branch, and gets neither the tag nor the delete.
A slug's local `archive/<slug>/*` tags that origin lacks are pushed before its weft branch is deleted.

A branch is left out of the listing when a run another machine owns needs it, or when the local board cannot judge it:
a slug the local board lacks, or a name that ends in the slug of a run that stands or that another machine owns.
A branch whose run stands at its entry on origin's board is listed as skipped, with a reason, and kept.
The runs are read again under the teardown lock, so a run that claimed the slug since the listing keeps the branch.
When origin or its board cannot be read, `origin_only_skipped_reason` names the cause, every such branch is kept and the exit code is unaffected.

New files and seams:

- `internal/fabricengine/cleanuporiginonly.go` reads the branches and the run ledger.
- `internal/fabriccore/cleanup.go` holds the rules that pick and classify them.
- `Topology.SetRunOwnerReader` lets the CLI hand in the owner check; with none set, no origin-only branch is listed.
- `fabriclayout.LedgerRun` gains `Running`, which `boardengine.FabricReplay.Runs` fills from the entry's status.

## Squash-merged task branches

`checkUnlandedRemoteTip` passed a tip only when another ref held its commits or merging it into the default branch left that branch's tree unchanged.
A squash merge leaves the commits in no other ref, so once the default branch moved on, the branch was kept as not landed for good.

A task branch whose tip is the head commit of a merged pull request now counts as landed, whatever the default branch holds.
`internal/fabriccli/mergedpr.go` asks GitHub for the closed pull requests from the branch, and only for a tip that failed the other checks.
`CleanupRemoteWarp` takes the lookup as a `MergedPRLookup` parameter, since `fabricengine` imports no GitHub client.
A failed lookup keeps the branch and is named in its reason.
The archive tag push and the lease on the observed tip are unchanged.

The merged-pull-request match is one more way to pass the landed check, ahead of the existing ones:
when it fails, the check still merges the tip into the parent as before.
`mergeChangesNothing` moved unchanged from `destroy.go` to `dirtiness.go`.
`runCleanupWithFlags` moved from `fabric.go` into the new `internal/fabriccli/cleanup.go`, so the file-length ratchet for `fabric.go` is gone.

## Design decisions

- A weft branch of a review pair is its author's.
  A branch only origin holds, whose slug has a local set-aside tag on a commit whose origin record carries the review mark, is listed as skipped and never archived or deleted.
  A set-aside tag whose commit lacks the mark, as a replay makes, keeps nothing, and a tag or record that cannot be read keeps the branch.
  The rule is stated in `pattern/PATTERN-pair-remote.md` and `pattern/PATTERN-fabric-boundary.md`.
- Two gaps in that rule are accepted and named in `pattern/PATTERN-pair-remote.md`:
  a pair made by hand on another machine with no board entry,
  and a review pair whose slug differs from the slug its branch name gives.
- `--remote` no longer requires `--apply` in its flag text; without `--apply` it reports what it would delete.

Closes #471
Closes #472

## To check by hand

- A weft branch of a review pair that only origin holds can still be swept in the two accepted gaps above.
  Check that these gaps are acceptable (`internal/fabricengine/cleanuporiginonly.go`, `setAsideTagReviewed`).
- `fetchMergedPR` in `internal/fabriccli/mergedpr.go` reads one page of closed pull requests from a branch.
  A branch with more closed pull requests than a page holds reads as having no older one, and is kept.
- The GitHub lookup of merged pull requests was exercised only through the `SetMergedPRForTest` seam and a unit test of the matching;
  no run against a real GitHub repository was made.
- The cause of issue #471's landed-task case, why that weft branch stayed on origin when its task branch was deleted, is not addressed.

## Merge danger

**Door:** one-way

The change reaches `internal/fabricengine`, `internal/fabriccore`, `internal/fabriccli`, `internal/fabriclayout`,
`internal/boardengine/replay.go` and the two pattern documents.
The `--remote` JSON output gains `origin_only` on entries and `origin_only_skipped_reason`.
**Blast radius:** fabric
