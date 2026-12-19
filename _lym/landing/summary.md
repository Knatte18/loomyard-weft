# Answer more git reads in process; copy hub templates without a push

Most git processes in the git-heavy test packages are started by production code: the board engine, the landing code and the fabric verbs that hub fixtures drive.
This change cuts git processes where those reads and writes go through: the shared git layer and the hub template copy.
Every verb and every fixture built through them gets the cut, in tests and in production.

## What changes

- **Ancestry with equal ends.**
  `gitrepo.Repo.CommitsNotIn`, `FirstParentsNotIn` and `IsAncestor` answer two equal full SHAs with no git, after an in-process check that the commit exists.
  The Bolt sync asks these in a row while HEAD and its upstream are one commit.
- **`MergeHeadPresent`** reads the MERGE_HEAD file from the per-worktree git directory, as `MergeHeads` does, in place of `git rev-parse --verify MERGE_HEAD`.
  The answer differs only for a MERGE_HEAD file that holds no commit name.
- **`HasUnpushed` and `HasUnpulled`** resolve HEAD and the upstream's tracking ref in process.
  When both resolve to one commit they answer false with no git; every other case runs the same `rev-list --count` as before.
- **`StageAndCommit` commits first.**
  It runs `git diff --cached --quiet` only when the commit fails, to tell "nothing to commit" from a failure.
  A pre-commit hook would now run on a call with nothing staged; the git layer's own hooks directory holds none.
- **`ConfigEntries` reads in process**, through the new `gitexec.RepositoryConfig`.
  That export returns the config entries of every scope from the per-directory config cache.
  `git config --get-regexp` still answers for a handle that runs git through a wrapper,
  for a pattern Go may read apart from git (one that does not compile, has a leading `!` or holds an upper-case letter),
  and for a config the in-process read cannot answer.
- **`Fetch` runs one `git fetch --prune origin`** in place of a plain fetch and a second, pruning fetch.
  It does so only where that fetches and prunes the same refs:
  every fetch refspec of origin lands under `refs/remotes/`,
  the checked-out branch's remote is origin or unset,
  and neither `fetch.pruneTags` nor `remote.origin.pruneTags` is on.
  Anywhere else the two fetches run as before.
- **Fabric's auto-gc switch-off** writes `gc.auto` and `maintenance.auto` only where a store's own config does not already hold the value.
  Every pair add ran both writes in both stores.
- **A hub template copy** in `internal/hubforge` keeps its one git process, the amend that folds the relocated binding into the board's HEAD.
  It no longer force-pushes that commit to its own records bare, which started a push, a receive-pack and pack transfer children per copy.
  It writes what the push wrote, in process:
  the amend's loose objects into the bare, the bare's upstream ref, the board's remote-tracking ref,
  and the tracking ref's `update by push` reflog entry, which fabric's origin-rewrite check reads.
  The ref names come from the template build.

`internal/gitrepo`'s package doc, `PATTERN-gitrepo-client-boundary`'s background, `internal/hubforge`'s package doc,
and the preambles and index entries of the `git-call-census` and `test-git-call-sources` studies record the changes.
`MergeHeadPresent` leaves the list of git-running methods in `cmd/lym/gitrepoboundary_test.go`.

## Design decisions

- The cuts land in the shared git layer, not in the board engine or landing code themselves:
  both reach git only through `internal/gitrepo`, and the census of their git processes names these `gitrepo` calls as their busiest.
- Each in-process answer keeps the git call as its fallback wherever the in-process read could answer differently, so no caller sees a changed answer outside the cases named above.
- `HasUnpushed` keeps no answer across calls: another process can commit or push at any time,
  so only the case both ends resolve to one commit is answered in process, read afresh on each call.
- The census's ranks 6, 8, 10, 11 and 12 are not built: in-process ref verification, kept ancestry answers, a kept git version probe, a left-right ancestry count and batched `ls-remote`.
- Two review findings on `internal/boardengine`'s tests already hold in the tree and take no change:
  `TestReconcileOrigin_EndedRuns` installs the Bolt replay in each subtest after it takes its hub,
  and `newOwnerFixture` derives the copy's paths from the template fixture through `filepath.Rel`.

## To check by hand

- The git process counts of `internal/boardengine`, `internal/loomcli`, `internal/battencli` and `internal/landingshed`
  in the package cost rows after this change's test runs, against the earlier counts of 4,090, 7,157, 5,464 and the landingshed row.
  No before-and-after run was made in this change.
- `Fetch` in a repository whose branch tracks a remote other than origin, or with `fetch.pruneTags` on:
  it must keep the two-fetch path; no test sets either.
- The template copy's reflog entry on Windows, where the board's reflog file is written by appending a line.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo
