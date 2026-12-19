# gitrepo: answer git reads in process where go-git matches git

The fabric engine is the costliest package by `git` processes in tests,
and most of those processes are started by production code, not by test setup.
This moves many of its reads from a `git` child to go-git and the `dotgit` geometry,
with `git` still answering wherever the in-process read could differ.
Writes, merges and pushes stay `git` processes.
The changed methods are in the shared `gitrepo` client, so every caller gets the new behaviour, not only fabric.

## What changes

- The ref listings (`ForEachRef`, `RefTips`), `BranchCheckouts`, `Reflog`, `VerifyCommit` and `HasCommit` answer in process.
- `IsAncestor`, `HasUnpushed` and `HasUnpulled` answer in process on a short history.
- `ConflictedFiles` and the tracked-file listing of `Files` read the index.
- `ExpireUnreachableReflog` takes several refs, so realigning a board expires its reflogs in one `git` run.
  A failure there now logs one warning naming all the refs.
- The fabric engine's test rig reads refs, the current branch and ancestry through `gitrepo` too.

## Design decisions

- **Fall back, never approximate.**
  A read hands the question to `git` when it cannot answer as `git` would.
  That covers a wrapped handle, a ref backend other than files, and environment variables such as `GIT_INDEX_FILE`
  that redirect what `git` reads.
  Each read has further cases of its own, stated on its doc comment.
- **Ancestry walks are bounded** by `inProcessWalkLimit` commits.
  go-git decodes every commit it visits, while `git` answers a long walk from its commit graph.
  The walk is not used on a repository with replace refs or a grafts file.
- **The `git` boundary pattern is updated** (`pattern/PATTERN-gitrepo-client-boundary.md`):
  ref listings are no longer listed as reads that run `git`.
- **Test assertions now depend on the code under test.**
  The rig's `refAt`, `headBranch` and `syncIsAncestor` read through `gitrepo`.
  Parity tests compare commit resolution and the current branch with `git`'s answers;
  the in-process ancestry walk behind `syncIsAncestor` has no parity test.

## To check

- **The `git` process count falls short of half.**
  In the fabric engine's fastest test run it went from 8,418 to about 5,400, a fall of about 36%,
  where the aim was half.
  The remaining processes stay, and the half target is not met.
  The fall of about 36% includes the saving from the test rig's own reads moving in process.

## Merge danger

**Door:** two-way
**Blast radius:** `gitrepo`
