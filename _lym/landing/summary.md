# Read the run ledger's history through git, paged and bounded

`fabric pull` ran for minutes at a full core on a board branch of tens of thousands of commits, while holding the board write lock and the push lock.
The cause was `readEndedStep` in `internal/fabricengine/replay.go`.
To decide which runs origin has ended, it listed the ledger file's whole history through go-git's `Log` with a path prefix before it judged a single commit.
That decodes every commit on the board branch and diffs its trees in process.

## What changes

- **git's own path walk.**
  The ledger file's history is read with `git log --first-parent -- <ledger file>` through `gitrepo.Repo.FirstParentPathCommits`, never go-git.
  The method takes a limit, which git honours by stopping its walk, and a floor, whose own history git leaves out.
- **A page at a time, newest first.**
  `fabriccore.EndedSetFacts` loses `HistoryRead` and gains `HistoryEnded`.
  `EndedSetNext` asks for the next page only once every commit read so far is judged and a slug is still undecided.
  The engine reads 64 commits a page, so a slug decided near the tip ends the walk there.
- **A floor that bounds the walk.**
  A slug the ledger never held, such as a run created locally and not yet pushed, would still page through the whole history.
  The walk now stops at the floor, `EndedSetFacts.Floor`.
  That is the commit of origin's history the local board commits start from: the one first parent among them that is no local commit.
  A board realigned after a squash uses origin's twin of the last-held tip, now kept as `RealignFacts.TwinCommit`.
  The floor's own ledger is judged last and stands for every older commit, so a slug it does not hold reads as not ended.
  The Bolt pull, the replay after a rejected push and the realign set the floor.
  The weft pull, the landing check and the origin reconcile pass none and keep the paged walk unbounded.

## Design decisions

- The ended-set read stays under the board write lock and the push lock.
  The slugs it judges come from the local commits ahead of upstream, which are read under those locks,
  so the replay sets aside exactly the commits that were judged.
  Moving the read before the lock would split `BoltPullRule` into a pre-lock read and an under-lock recheck.
  The bounded walk makes the read under the locks short instead.
- The walk now follows the first-parent chain only, where go-git's walk followed every parent.
  The board branch is linear, being replayed and rebased onto origin, so no ledger change lies off that chain.
- Local commits with no single first parent outside them, such as a head that shares no history with origin, get no floor and keep the unbounded paged walk.
- A slug held only in origin's history older than the floor reads as not ended where it read as ended or removed before.
  A run the local ledger holds with a created stamp cannot match such an entry,
  since the floor's ledger, which the local commits start from, would hold it too.

## Tests

- `internal/fabriccore/endedrun_test.go` adds rows for a judged page asking for the next while the history runs on,
  a slug found before the history ends ending the walk, and an empty last page ending with the slug undecided.
- `internal/fabriccore/boltrealign_test.go` pins the twin's SHA for each realign case.
- `internal/gitrepo/firstparentreads_integration_test.go` adds rows for the limit and for the floor.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
