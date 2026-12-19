# Cut a pair add's git processes and read landing history once

A pair add, and every test fixture that builds a pair, starts fewer git processes.
The git layer now answers several questions in process that it used to ask git,
and the fabric engine stops starting git where a read or the clone already settles the answer.
Production behaviour stays the same.

## What changes

- `gitrepo.Repo.DropRemoteTracking` reads in process whether the remote-tracking ref and each upstream key exist.
  It runs `update-ref -d` and `config --unset` only for the ones that do.
  A new branch, which has none of them, costs no git.
- `gitrepo.Repo.HasUnpushed` answers true with no git for a detached HEAD,
  and for a branch that no config scope gives a merge ref.
  `rev-list --count @{u}..HEAD` fails in both cases, which the method already folded into true.
- `gitrepo.Repo.RepairWorktree` rewrites a moved linked worktree's registration in process.
  It writes the one line `git worktree repair` writes, the real path of the worktree's `.git` entry.
  It does so only when the worktree's `.git` file names a git dir of the same repository,
  the registration already holds an absolute path, and no `worktree.useRelativePaths` setting is present.
  Anything else runs git as before.
- `gitrepo.Repo.FirstParentMessages` lists nothing, with no git, for an `A..B` range whose ends resolve to one commit.
- `gitrepo.CloneQuery` gains `Config`, settings the clone writes into the new repository.
  The fabric clone passes `gc.auto=0` and `maintenance.auto=false`, the settings a pair add already writes on its first run.
  A freshly cloned hub's first pair add therefore writes no config for them.
- `fabricengine.UnsettledLandings` reads the board's history once for all the landings the board file lacks,
  instead of once per landing.
  The records hold of a pair goes through the same read.
- The post-checkout hook takes the worktree root from its working directory.
  git runs a non-bare repository's hooks from the root of its work tree, so `git rev-parse --show-toplevel` is no longer needed.
  Each branch checkout and worktree add starts one git fewer.

## Figures

The git census of `docs/research/git-call-census.md` counted one hub build and one hub build plus one `AddPair`,
before and after the change, in `internal/hubforge`'s `TestNewHub`.

| | before | after |
|---|---|---|
| hub build alone | 55 | 56 |
| hub build and one pair add | 104 | 89 |
| one pair add | 49 | 33 |

The run of `internal/fabricengine`'s git-backed tests started 5,819 git processes before the change and 5,466 after.

## Design decisions

- **The two pushes of a new pair stay two.**
  The code branch and the records branch live in two local repositories,
  and one `git push` sends from one repository's object store, so the two cannot become one push.
  Each push still costs the push, its transport children, the tracking-ref write and two upstream config writes.
  Those 18 processes are most of what a pair add still costs.
- **A pair add still costs more than half its old count.**
  The aim was at most half of 49, so 24 or fewer, and the change reaches 33.
  The rest would need writes git makes today to be made in process: the tracking ref and its reflog entry, and the upstream config.
  Writing refs and config beside a running git, under its lock protocol, is a larger change than this one.
  It is left out.
- **The origin probes stay.**
  The two `ls-remote` probes of an add find a branch a removed pair left on origin, so they run on every add.
- **The repair is the one write made in process.**
  It writes into the worktree's git dir, never the work tree, and it writes nothing wherever git's repair might do more.
  The package doc of `internal/gitrepo` names it.

## To check by hand

- On a machine whose git has `worktree.useRelativePaths` on, a pair add still repairs through git.
  No test covers that setting.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
