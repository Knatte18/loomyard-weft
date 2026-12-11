# fabric: fix seven faults that lose or misreport git state

Seven faults in fabric and the push ledger, most of them on a failed read or a race.

- **Resuming a killed anchor move** discarded every uncommitted change under the wired names at both anchors,
  including files written after the kill.
  The resume now refuses, naming the paths, while the weft holds a change the move did not make.
- **`DropLocal`** could reset a branch past a commit made after it tagged the tip, leaving that commit untagged.
  It now refuses when the branch has moved.
- **`keepArchiveTag`** recorded `tag_created` for a tag that already stood.
  It records one only when it creates the tag.
- **A records replay** went on when origin's board tip could not be read, and could push back the records of runs
  origin had ended.
  The read error now stops it.
- **`fabric prune`** treated a failed dirtiness read of a stale records worktree as clean and force-removed it.
  Such a worktree is now protected unless `--force` is given.
- **`fabric remove`** treated any failure to read the origin remote as "no origin" and removed the pair locally.
  Only `gitrepo.ErrRemoteNotConfigured` takes that path now; any other error fails the removal.
- **`PruneLedger`** deleted a gone worktree's entry that still held hand-overs, dropped landings or held records.
  It now keeps those, and reads the worktree again under the ledger lock.

The fabric bug-hunt study under `docs/research` records these seven as fixed.

## Design decisions

**Which leftovers an anchor move owns** (`fabriccore.UnaccountedMoveChanges`).
The move record does not list the paths the move rewrote, so ownership is judged from the weft's status and content.
A copy under the new anchor is the move's own when it holds what `HEAD` holds at its source,
and a deletion under the old anchor is the move's own when such a copy is listed.
Renames may be staged or unstaged.
Any change of the anchor marker file counts as the move's own, so an edit of it after the kill is still discarded.
The content comparison uses the new `gitrepo.Repo.HashFile`, and compares a symlink by its target.

**`DropLocal` and concurrent commits.**
A session commits under no lock, so the tip is read again before untracked files are removed
and once more before the reset.
A commit that still lands between that last read and the reset is recovered from `ORIG_HEAD`:
it is tagged, recorded as `commits_dropped` and returned as an error.
These errors come after the gate checks, so unlike a gate refusal they can leave an archive tag behind,
or one branch of the pair already moved.
The refusal just before the reset can also follow the removal of untracked weft files that origin's tip tracks,
leaving the branch unmoved and those files gone.

**Records replay.**
The board tip is now read only when a local commit touches a run,
so an unreadable tip does not stop a replay that has no run to judge.

## To check by hand

- `fabriccore.UnaccountedMoveChanges` accepts these leftovers of a killed anchor move: a change of the marker,
  a staged rename, a staged addition or untracked copy under the new anchor that matches its source,
  and a staged or unstaged deletion under the old anchor with such a copy.
  Compare them with the states a kill can leave.
- `ReplayStopsWhileOriginsBoardTipIsUnreadable` in `internal/fabricengine/broadsync_test.go`
  points the board branch's upstream at a branch origin lacks and asserts the tip read's error.
  Confirm that the row fails at that read.
- The resume case in `internal/fabriccli/anchor_integration_test.go` builds the killed state by hand,
  with `git mv` and a written move record, rather than killing a move.
  Confirm that state matches what a kill leaves.
- No added test covers the symlink comparison during a resume,
  an origin remote with an unparseable git config (the test uses a missing records repository),
  or a worktree made again at the same path while `PruneLedger` runs.

## Merge danger

**Door:** two-way
**Blast radius:** hub
