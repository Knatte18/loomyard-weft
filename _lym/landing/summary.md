# Answer more of gitrepo's local reads in process through go-git

The git layer in `internal/gitrepo` started a git process for many reads that need only refs, the index or a few commits.
The fabric engine runs them constantly, in production verbs and in every hub a test builds.
This change answers those reads through the go-git handle and the `dotgit` readers already in the package.
It falls back to the unchanged git command wherever the in-process read cannot answer exactly as git would.

## What reads in process now

- **Ancestry.** `IsAncestor`, `HasUnpushed` and `HasUnpulled` walk the history through go-git when both ends resolve in process
  (a full hex name, `HEAD` or a full ref name, tags peeled).
  The walk stops after 500 commits and asks git, since git's commit graph answers a long history faster than go-git decodes it.
  A shallow history also falls back to git.
- **Ref listings.** `ForEachRef`, `RefTips`, `BranchCheckouts`, `Reflog`, `VerifyCommit` and `HasCommit` read refs, worktrees and reflog files in process.
  Git still answers a glob pattern, a missing object, a malformed or absent reflog, a bare repository's branch checkouts,
  and any revision `commitOf` does not resolve, including every not-found answer.
- **Index.** `ConflictedFiles` and the tracked listing of `Files` read the index in process.
  Git still answers untracked or ignored listings, a pathspec that is not a plain path, a listing with an unmerged entry,
  a submodule conflict and an index go-git cannot decode, such as a split or sparse index.
- Every in-process read runs git for a handle that wraps its git runs, and for a repository whose `extensions.refStorage` is not `files`.
  The shared gate, revision resolver and bounded walk are in `internal/gitrepo/inprocess.go`.

The fabricengine test rig's own `refAt`, `headBranch` and `syncIsAncestor` helpers now read through the same reader instead of running git.

## Figures

A tier1 run of each package with `-parallel 1` and the costkit git census counted these git processes, before the change and after:

| package | before | after |
|---|---|---|
| `internal/fabricengine` | 7,037 | 6,020 |
| `internal/fabriccli` | 3,391 | 3,012 |

The fabricengine figure after was taken before the last commit, which answers an absent ref in the rig with no git.
That commit targets the 173 `rev-parse --verify` calls of the after census, which read refs the rig expects to be gone.
No figure was taken after it.

## Design decisions

- The intended target was to halve the fabric engine's tier1 git processes, from 8,418, by moving reads.
  That is out of reach: the before census of fabricengine holds 2,163 child processes, the transport of pushes and fetches and their connectivity checks,
  and 2,575 processes that fixture setup starts (the two overlap).
  Writes, merges, pushes and fetches stay git processes, and so does the porcelain status,
  whose go-git counterpart ignores `core.excludesFile` and CRLF handling.
- The first-parent log walks (`FirstParentChain`, `FirstParentMessages`) stay git: the package already records that go-git takes tens of seconds on a long history.
- The test kit `internal/gitkit` still runs git for its read helpers (`RevParse`, `CurrentBranch`, `BranchExists`), which every package's tests share.
- `commitOf` does not honour `refs/replace/`; git does. No repository the fabric engine manages holds replace refs.
- No write sequence was batched into fewer processes.

## To check by hand

- The new parity rows in `internal/gitrepo` (`TestParity`'s ref listing step and `TestMergePrimitives`' conflict and `Files` steps) have not run yet.
- No in-process read was tried on a split or sparse index, a SHA-256 repository or a branch being rebased in a linked worktree; each should fall back to git.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo
