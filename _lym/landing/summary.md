# Remove a pair whose records worktree holds a read-only directory tree

A pair removal failed when its records worktree held a directory without owner write, such as a read-only module or plugin cache a timing run had written into scratch.
`git worktree remove` dropped the registration and then failed with Permission denied on the directory.
The follow-up recursive delete failed the same way, since no entry of a directory without owner write can be unlinked.
A resumed removal then failed differently: it read the leftover directory's dirtiness and committed its pending records through git, which answered "not a git repository".
Only a manual delete let the removal finish.

## What changes

- **A leftover directory is made writable, then removed again** (`destroy.go`, `leftoverremove.go` in `internal/fabricengine`).
  When the recursive delete of a deregistered worktree directory fails for permission,
  `removeWorktreeLeftover` gives every directory under it the owner's read, write and search bits and tries once more at once.
  The pass runs through an `os.Root` at the hub, so a symlink cannot carry a mode change outside it.
  Files and links keep their bits, since unlinking them needs only the parent's write bit.
  The late-writer retries are unchanged.
- **A records directory git no longer registers is removed, not checked** (`weftwiring.go`, `remove.go`).
  `weftDirDeregistered` reports a directory at the pair's records worktree path that the records repository no longer lists.
  For such a directory the removal reads no sibling dirtiness and commits no pending records,
  and `removeWeftWorktree` deletes it as the removed worktree's leftover instead of running `git worktree remove` on it.
  The local records branch delete and the registration prune run as before.
  A directory holding a `.git` directory is a repository of its own and stays out of this path.
  So does any directory while the records repository's worktrees cannot be listed,
  so a failed listing never turns a real worktree into a leftover.

## Design decisions

- `removeWorktreeLeftover` stays in `destroy.go`, the one file permitted a destructive primitive.
  Its seam, its retry bound and the owner-writable pass, which deletes nothing, move to `leftoverremove.go`.
  `destroy.go` is over the file-length cap and may only shrink, so its ratchet entry in `cmd/lym/filelength_test.go` drops to the new length.
- The fabric boundary background in `pattern/PATTERN-fabric-boundary.md` names the executor's new reach:
  a deregistered records directory with no git run in the same call, and the owner-writable retry.
- The permission pass is fabric's own rather than a reuse of the temp-root sweep's helper in `internal/lymtemp`:
  fabric's destructive steps stay contained under the hub through `os.Root`, which that helper does not do.
- The deregistered check lives in the engine's reads and runner, not in the removal rule in `fabriccore`.
  The rule's facts and action list are unchanged: the sibling still reads as present and still gets its removal action, and the runner picks the leftover path.

## Tests

`TestRemove_ArchivesTheRecordsTipAndTearsThePairDown` in `internal/fabricengine/broadflows_test.go` gains a table of two rows, each on a real hub with a committed file under a read-only `scratch/cache` in the records worktree:

- `RemovesARecordsWorktreeHoldingAReadOnlyTree` removes the pair with no prior failure.
- `FinishesARecordsDirectoryGitDeregisteredAndLeft` first runs a `git worktree remove` of the records worktree with its root read-only.
  git drops the registration and fails, leaving the directory with its `.git` file, and the removal then runs without force.

Both rows assert that `Remove` succeeds and that the code worktree and the records directory are gone.
They skip on Windows and as root, where directory mode bits do not bar an unlink.

## Merge danger

**Door:** one-way
**Blast radius:** fabric
