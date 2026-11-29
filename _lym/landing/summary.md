# Code-tip and HEAD reads answer from memory while their refs stay put

The prime's `lym batten overview` process used about 29% of a core with eight runs in flight.
Over its 5.8 days of life, its own user time was about 123,000 CPU seconds, and its waited-for children used about 2,000.
So the cost was in-process work, not spawned git commands.

Each frame of the window reads the dobby's view, and every run in it costs three code-tip reads:
one for the act inputs `DobbyRuns` reads, one in `settleCodeTip`, and one more for the `Owes` cell in `DobbyRunCells.Of`.
`settleCodeTip` also asks `HeadContains` whether the pair's HEAD holds the tip.
Each code-tip read opened a fresh go-git handle and walked the pair's records branch first-parent to its root.
A pair's records branch carries the hub's records history from before its fork, so that walk is long.
The read then decoded the record at the transition commit and checked the tip against origin's code branch.
None of these answers changes while the refs they read stay where they are.

## What changes

- `gitrepo.LogQuery` gains `MessageFilter`.
  With a `Limit`, the walk ends at the last commit the filter keeps.
- `lastTransitionCommit` uses that filter with `Limit: 1`, so finding a run's newest transition reads only the history since that transition.
  This also serves the hand-over and push-classification readers that look up the same commit.
- `OriginCodeTip` keeps its newest reading per records repository, code checkout and slug,
  keyed by the records branch tip and origin's fetched code branch tip.
  While both tips are unchanged it returns the kept reading after reading the two refs, with no history walk, tree read or ancestry check.
- `fabricengine.HeadContains` keeps its newest answer per worktree, keyed by the HEAD commit and the sha it was asked about.
  It keeps an answer only when HEAD is the same commit after the walk as before it.
  An unborn HEAD is passed straight through.

## Design decisions

- The cache sits in fabric, not in the overview's frame source.
  Both answers are functions of the commits their refs name, so a cache keyed by those SHAs is never stale and needs no file watching or timeout.
  The dobby's own ticks call the same readers and save the same work.
- Each key keeps one entry, the newest one.
  Memory therefore grows with the number of slugs and worktrees the process has seen, not with how often their refs move.
- The tip of origin's code branch is now read before the records history.
  A run whose records name no tip used to skip that ref read.
  It now pays for the read, so the read can be part of the key.
- The overview still reads each run's act inputs twice per frame, and it still reads the board, the owners and the pause record on every frame.
  This change leaves those reads as they were: once the history walks are gone, what remains is file reads.

## Tests

- `TestOriginCodeTipAnswersUnmovedRefsWithoutReadingHistory` reads a code tip, deletes the commit object at the records branch's tip and reads it again.
  Only a kept reading can answer the second read.
- `TestHeadContainsAnswersAnUnmovedHeadWithoutWalkingHistory` does the same for `HeadContains`, deleting HEAD's commit object.
- The `Log` table in `TestReportReads` gains a first-parent row and a limited row for `MessageFilter`.
- `gitkit.RemoveLooseObject` deletes one loose object from a test repository's store, resolving a linked worktree's common directory.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
