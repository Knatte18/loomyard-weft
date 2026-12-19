# fabric, gitrepo: cut a pair add from 49 to 37 git processes

A pair add starts many git processes, and every package that builds pairs in its tests pays for them.
This change answers some of those git calls in process.
One `fabricengine.Add` goes from 49 to 37 git processes,
counted as `docs/research/git-call-census.md` describes.

## What changes

- `gitrepo.Repo.DropRemoteTracking` starts git only for a tracking ref or upstream config key that may exist.
- `gitrepo.Repo.HasUnpushed` answers true with no git for a detached HEAD or a branch no config scope gives a merge ref.
- `gitrepo.Repo.RepairWorktree` rewrites a moved worktree's registration in process
  where `git worktree repair` would write the same line, and runs git otherwise.
- `gitrepo.Repo.FirstParentMessages` lists nothing with no git for a range `A..B` whose ends resolve to one commit.
- `UnsettledLandings` reads the board history once per call for every landing the board file lacks,
  instead of once per landing.
- The `post-checkout` hook takes the worktree root from `pwd -P` instead of `git rev-parse --show-toplevel`.
- `dotgit.ReadGitFile` is now exported.

The in-process answers for the tracking ref and the missing upstream apply only where the `Repo`'s reads run in process,
so a ref backend other than files still goes through git.

The tests of `internal/fabricengine` itself make 5,084 git calls with this change.
There is no figure for them from before it, so no saving is claimed there.

## Design decisions

- The target was at most half the git processes of a pair add, and this change stops short of it at 37.
  A first push's tracking-ref and upstream-config writes still run through git;
  making them in process is follow-up work.
- The pair add still pushes twice.
  The code store and the records store are two local repositories in both hub layouts,
  and one push sends from one object store.
- The `ls-remote` probe stays where the add makes the branch.
  It runs then to find a branch that a removed pair left on origin, and production behaviour is meant to stay the same.
- The landing history is still read with `git log`, because that walk grows with the history.
- The registration write is the one write in the git dir made in process.

## To check by hand

No test was added or changed.

- `internal/fabricengine/add.go`, `Add`: the pair add costs 37 git processes, above the target of 24.
- `internal/fabricengine/spawn.go`, `SpawnPairPush`: the two pushes are not folded into one.
- `internal/fabricengine/add.go`, `readBranches`: the origin probes still run on every add.
- `internal/gitrepo/push.go`, the tracking-ref drop in `DropRemoteTracking` and `headLacksUpstreamInProcess`:
  both must fall back to git on a reftable store, and no test builds one.
- `internal/fabricengine/clone.go`, `cloneRepo`: the clone must pass no `gc.*` or `maintenance.*` settings,
  which only `housekeeping.go` may write.

## Merge danger

**Door:** two-way
**Blast radius:** git
