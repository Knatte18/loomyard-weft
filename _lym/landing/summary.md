# Sweep origin-only and squash-merged branches in fabric cleanup

`lym fabric cleanup --remote` left two kinds of leftovers on origin.

- A weft branch with no local copy was never listed, because the sweep took its branches from the local weft repository alone (issue #471).
- A squash-merged task branch was kept as not landed once later work on the default branch edited the same lines (issue #472).

## Weft branches that only origin holds

With `--remote` the sweep also reads the weft origin's branches.
It lists each fabric-named one that has no local branch, no live pair and no run that still needs it.
The entry carries `origin_only: true`.

With `--apply` the branch goes through the same detached teardown child as any other orphan.
The child tags origin's tip, pushes the tag and deletes the branch, leased on the tip the sweep listed.
A branch that moved since the listing gets neither the tag nor the delete, and its `remote_kept_reason` says so.
`remote_pending: true` says the child finishes the delete after the command ends.

A run needs its branch when another machine owns it, or when its board entry still has a run status.
Both are read from the board at origin's tip, since the local board may lag behind another machine.
When origin, its board or an owner cannot be read, no such branch is listed.
`origin_only_skipped_reason` then names the cause, and the exit code is unaffected.

## Squash-merged task branches

A task branch that fails the landed check is now looked up among the closed pull requests from that branch.
When a merged one has the branch's tip as its head commit, the branch counts as landed, whatever its parent branch was.
The archive tag push and the lease on the observed tip are unchanged.
A failed lookup keeps the branch and is added to its reason.

## Design decisions

- A branch whose board entry still has a run status is kept, which the issue did not ask for.
  On a re-cloned hub, or right after a run is adopted, such a branch is the only copy of the run's records branch.
  Deleting it would make the next pair of that slug start from an empty history.
- Branches kept for a run are left out of the listing instead of being shown as protected.
- The pull request lookup runs per branch, and only for a branch that would otherwise be kept.
  It avoids listing every closed pull request of the repository.
- The proof is tied to the commit: a branch that got new commits after its pull request merged is still kept.
- `Topology.CleanupRemoteWarp` takes the lookup as a function, since `fabricengine` imports no GitHub client.
- With no owner reader set on `Topology`, the sweep lists no origin-only branch, so a missing wiring deletes nothing.

## Moved code

The body of the cleanup verb moved from `internal/fabriccli/fabric.go` to `internal/fabriccli/cleanup.go`.
`mergeChangesNothing` moved from `destroy.go` to `dirtiness.go` in `internal/fabricengine`.
Both moves keep files within the file-length limits, and `fabric.go` leaves the list of files over the cap.

## Tests

The command-level cleanup scenario covers both sweeps as a dry run and with `--apply`, against real repositories.
It includes a branch owned by another machine, one with a run status and one with no merged pull request, all of which stay.
Table rows in `internal/fabriccore` cover the listing, the moved tip and the merged head.
The GitHub answer is a substitute in these tests, and the choice among listed pull requests has a table test of its own.

## Merge danger

**Door:** one-way
**Blast radius:** fabric
