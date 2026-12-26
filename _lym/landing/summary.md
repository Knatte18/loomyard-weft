# Discard what a landing batch's gate changes in tracked files

A landing batch is gated in the leader's task worktree, detached at the chain commit.
A gate that rewrote a tracked file, such as a package restore rewriting `packages.lock.json`,
left the worktree unable to go back on its branch, and Finalize halted.
The C# farm trial (`docs/research/csharp-farm-trial.md`, fault 1) hit this.

The changes a gate run makes to tracked files are now discarded right after it.
The worktree is clean before the first run, so those changes are never work of the task branch.

- `fabricengine.DiscardDetachedChanges` resets the tracked files to `HEAD`.
  It refuses a worktree that is on a branch, and leaves untracked files in place.
- `gateChainCommit` wraps every verify call with that discard, reached through the new `DetachDeps.Discard` seam.
- A pause can stop the command inside a verify call, which then finds the tree dirty from the stopped command's own writes.
  The call is made again when the discard leaves the tree clean, so no queued run is blamed for writes to tracked files.
  An untracked, unignored file the stopped command left still keeps the dirty result, which can blame a queued run.
- Only the batch gate changes.
  A run that gates alone still stops when its gate rewrites a tracked file.
- A leader killed during the batch gate, after such a rewrite, still halts on resume and names the dirty paths.

`errNoParentPair`, `landingParentTarget` and `parentLedgerKey` move unchanged
from `internal/loomcli/landingdeps.go` to `landingparentpush.go`, to keep the former within its file-length ratchet.

## To check by hand

- A batch gate that a pause stops after it rewrote a tracked file must not come back dirty and mark an innocent queued run failed
  (the `gate.verify` wrapper in `gateChainCommit`, `internal/landingshed/finalize_batch.go`).
  No test reaches the branch that keeps a dirty result because the tree is still dirty after the discard.
- `DetachDeps.Discard` must appear wherever the landing seams are listed in full:
  the fixture in `internal/testkit/envkit/envkit.go`,
  and the `intentionallyNil` tables in `internal/battencli/rig_test.go` and `internal/loomcli/wiring_seams_test.go`.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` was not run, though its ratchet table changed.
  Run it with `go test ./cmd/lym -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`.
- The C# case itself, a restore rewriting lock files on a farm or on the hub's machine, was not rerun.

## Merge danger

**Door:** two-way
**Blast radius:** landing
