# Code-tip and HEAD reads answer from memory while their refs stay put

The prime's `lym batten overview` process showed 28.9% CPU in `ps`, an average over its life of 5 days 19 hours.
Eight runs were in flight when that was read.
Its window polls every one to eight seconds, and each frame reads a run's code tip twice through the run's act inputs.
A run that this machine owns and whose pair is present gets a third read in `settleCodeTip`,
which also asks `HeadContains` about the pair's HEAD when the reading names a tip.
Each code-tip read walked the pair's records branch first-parent to its root,
read the record at the newest transition and checked the tip against origin's code branch.
A pair's records branch carries the hub's records history from before its fork, so that walk is long.
Apart from a fabric config change, none of these answers changes while the refs they read stay where they are.

## What changes

- `gitrepo.LogQuery` gains `MessageFilter`.
  With a `Limit`, the walk ends at the last commit the filter keeps.
- `lastTransitionCommit` uses that filter with `Limit: 1`, so finding a run's newest transition reads only the history since that transition.
  The hand-over and push-classification code that looks up a run's code tip goes through it too.
- `OriginCodeTip` keeps its newest reading per records repository, code checkout and slug,
  keyed by the records branch tip and origin's fetched code branch tip.
  While both tips are unchanged it returns the kept reading, with no history walk, tree read or ancestry check.
- `fabricengine.HeadContains` keeps its newest answer per worktree, keyed by the HEAD commit and the sha it was asked about.
  It reads HEAD once and walks from that commit, so a kept answer belongs to the commit it is kept under.
  An unborn HEAD is passed straight through.
- `gitrepo.Repo` gains `CommitContains`, the same bounded walk from a given commit, and `HeadContains` calls it with HEAD's.
- `gitkit.RemoveLooseObject` is a new test helper that deletes one loose object from a repository's store.

## Design decisions

- The cache sits in fabric, not in the overview's frame source.
  Both answers, apart from a code-tip reading's machine, are functions of the commits their refs name,
  so a cache keyed by those SHAs needs no file watching or timeout.
  Every caller of the two functions in a long-lived process gets the same saving.
- Each key keeps one entry, the newest one.
  Memory therefore grows with the number of slugs and worktrees the process has seen, not with how often their refs move.
- A kept reading's machine comes from a status record whose path can depend on the fabric config,
  which is not part of the key.
  A config change therefore shows only once one of the two refs moves.
- The tip of origin's code branch is now read before the records history, so that it can be part of the key.
  A run whose records name no tip now pays for that ref read, and an unreadable code ref now fails its read.
- Other per-frame work is unchanged.
  The overview still reads each run's act inputs twice, and each `OriginCodeTip` call still loads the fabric config,
  resolves the records repository and opens go-git handles to read its two refs.
  Their share of the CPU time is not measured.

## To check by hand

- No profile of the overview and no after-change CPU figure exists, in `internal/battencli/overview.go`'s frame path.
  Profile one `lym batten overview` process with several runs in flight, before and after this change,
  to find the hot reads that remain and whether an unchanged poll now costs almost nothing.
- Cache invalidation of the code-tip reading, in `internal/fabricengine/originreads.go`:
  check that `TestOriginCodeTipReadsAgainOnceARefMoves` in `codetip_integration_test.go` covers it,
  with a moved records tip and a moved origin code tip each replacing the kept reading.
- Cache invalidation of `HeadContains`, in `internal/fabricengine/warpforward.go`:
  check that `TestHeadContainsWalksAgainForAnotherShaOrAMovedHead` in the same test file covers it,
  with another sha and a moved HEAD each replacing the kept answer.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
