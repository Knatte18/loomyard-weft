# gitrepo: write a push's tracking ref and upstream in process

After a push lands, `gitrepo` records it in the branch's remote-tracking ref, and on a first push it also sets the branch's upstream.
That took one `git update-ref -m "update by push"` and two `git config` calls.
Both writes now run in process wherever they can write exactly the bytes git writes, and still go through git everywhere else.
A pair add pushes twice, so it starts fewer git processes.

## What changes

- `internal/gitrepo/trackingwrites.go` is new. It holds both in-process writes.
- The tracking-ref write takes `<ref>.lock` with an exclusive create and writes the new object name into it.
  It then appends the reflog entry git would write and renames the lock over the loose ref.
  The reflog entry uses git's committer identity and its `core.logAllRefUpdates` rule.
  The old value comes from the loose ref or `packed-refs`, read while the lock is held.
- The upstream write takes `config.lock` the same way and writes the config file's content into it.
  It then appends `[branch "<name>"]` with the `remote` and `merge` lines, keeps the file's permission bits, and renames the lock.
  The result is the same bytes the two `git config` calls write.
- `SetBranchUpstream` uses the in-process write, so a push's upstream record and its other callers share one path.
- `PATTERN-gitrepo-client-boundary` now allows these writes in the git dir.
  A ref or config write there runs in process only where git would write the same bytes,
  under the lock file git takes for that file, and through git otherwise.
  The `PATTERN.md` entry, the pattern's background, the `gitrepo` package doc,
  and the git-call census preamble and index entry are updated to match.

## Design decisions

- Each write goes back to git, with the target file unchanged, whenever git might write something different.
- Both writes go back to git for:
  - a lock some other process already holds;
  - a wrapped handle or one that names its git dir;
  - a repository or environment whose config cannot be read in process.
- The tracking-ref write also goes back to git for:
  - shared-repository permissions, any `core.fsync*` setting, a bare repository, or an object format other than SHA-1;
  - `GIT_COMMITTER_DATE` set, or a committer identity git would make up or trim;
  - a new value that is not a full lower-case object name, or is all zeros, which git treats as a delete;
  - a symbolic or malformed loose ref, or a `packed-refs` entry that clashes with the ref's path.
- The upstream write also goes back to git for:
  - a name or value git would quote;
  - a config file that is not a regular file, or that may already hold a section for the branch.
- A held lock is left to git on purpose: git then waits it out or fails as it always has.
  The push still reports success, since its transfer already landed.
- A tracking-ref delete still runs git, since a delete may have to rewrite `packed-refs`.
- A failure after the reflog entry is written is returned rather than retried through git, which would log the move twice.

## Measured

One pair add of the hub template, with its two pushes and their children, ran 31 git processes on this change.
That covers every process from the add's status read to its second push's `for-each-ref`.
The same add ran 37 before this change; that figure comes from earlier work and was not measured again.
Neither `update-ref -m "update by push"` nor any `config branch.*` call ran in the new run.
The target was 24, so a pair add still sits above it.
The same measurement run also made a first add that pushes nothing.
It ran 19 git processes, and this change does not touch it.

## Tests

- In `TestPush`, the first-push step now checks that the config file ends with git's exact section text.
  It also checks that the tracking ref's reflog holds one entry in git's format and that no lock file is left.
- `TestPush_AFailedRecordAfterALandedTransferStillSucceeds` now also checks that a lock another process holds
  keeps the tracking ref where it was, and that the lock file is still in place.
- `TestOwnBranchPlumbing` now pushes an all-zero object name and checks that the tracking ref is deleted.

## To check by hand

- `internal/gitrepo/trackingwrites.go`, `updateTrackingRefInProcess`: an all-zero object name must go to git,
  which deletes the tracking ref, rather than be written into the loose ref.
  The guard declines it, and `TestOwnBranchPlumbing` covers the deletion.
- The process measurement: the 31 and 37 figures count the add that pushes twice,
  not the first add that pushes nothing, which ran 19.
  Check that the pushing add is the right measure of this change.
- `internal/gitrepo/trackingwrites.go`, `mayHoldBranchSection`: it is a conservative text check.
  A name that only looks like the branch's sends the write back to git, which is safe but costs a process.
- No test covers the reflog append when `core.logAllRefUpdates=false`, or a ref that is only in `packed-refs`.

## Merge danger

**Door:** two-way
**Blast radius:** git
