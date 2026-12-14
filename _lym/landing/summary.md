# Stop fabric pull spinning over the run ledger's history

`lym fabric pull` could run for minutes on one CPU core after its `rev-list` calls,
holding the board lock and the push lock, so other verbs in the hub stalled behind it.
The cause was the read of which runs origin has ended:
it walked the whole first-parent history of the board branch in process with go-git, diffing every commit's tree,
before it judged a single commit.

The read now uses git's own path walk (`git log --first-parent -- <ledger file>`),
takes it a page at a time, newest first, and stops at the first page that decides every slug.
The Bolt pull judges the ended runs before it takes the board lock and the push lock.
The other reads stop at a floor commit for ordinary local work.

Closes #451

## Design decisions

- **The Bolt pull judges the ended runs ahead of its locks.**
  The floor does not bound the walk for a stamped run that origin pruned before the floor and a local commit re-adds,
  so the Bolt pull walks the ledger's whole history holding no lock, then reuses that judgment under the locks
  for each run judged at the same upstream with the same created stamp.
  When the board or its upstream moved in between, the pull releases the locks and starts again, up to three times;
  the last attempt reads a run the judgment missed as not ended and logs it at Warn.
  `fabriccore.BoltEndedRuns` decides the reuse.
- **The floor** is the commit of origin's history that the local board commits start from.
  The pair's pull and push and the board's replay after a rejected push still stop their walk there.
  After an origin squash, the board's replay uses the twin of the realigned tip.
  The weft-side reads, which `lym fabric pull` also runs, never use the twin:
  on a board not yet realigned, they count the old unfolded commits as local,
  so their floor can lie far below the twin, or be missing.
  The floor's ledger stands for every older commit, and a slug it does not hold is read as not ended.
  `fabriccore.EndedWalkFloor` and `fabriccore.EndedHistoryFloor` decide it.
- **The floored walks stay unbounded in two cases**, still paged and using git:
  - The local commits have no single first parent outside them:
    a head sharing no history with origin, or two local lines on distinct outside parents.
    This is accepted as rare.
  - A slug is absent from origin's tip and also has no created stamp, so it could match a run of any age.
    An example is a weft run that no ledger holds.
- **Some callers pass no floor:** the gone-entry, landing-done and origin-reconcile reads.
  They do not hold those two locks.
- **Created stamps:** in the board's replay and pull reads,
  a run that the local commits created and then removed takes its stamp from a commit that held it,
  so it does not match an older run with the same slug.
  A run the board's head still holds takes its stamp, or none, from the head alone.
  The weft-side reads still take stamps from the board's head alone,
  so there such a run has no stamp and can match an older one.
- `gitrepo.Repo.FirstParentPathCommits` takes a limit and a floor,
  and `gitrepo.Repo.FirstParentsNotIn` is new.

## To check by hand

- `lym fabric pull` was not timed on a hub with a long board history, such as a checkout from before an origin squash.
- The floored walks of the pair's pull and push and of the board's replay after a rejected push
  read a stamped run that origin pruned before the floor, and that a local commit re-adds, as not ended,
  so they send that commit where the Bolt pull would set it aside.
  `ReplayReadsNoLedgerHistoryBehindTheLocalBoardCommits` in `internal/fabricengine/broadsync_test.go` pins that they keep it.
  Check whether they need the same split.
- `internal/fabricengine/replay.go`, `endedWalkFloor`:
  local commits with no single first parent outside them get no floor,
  so a slug the ledger never held walks the ledger file's whole first-parent history.
  Check that accepting this is right.
- `internal/fabricengine/broadsync_test.go`: check that the history paging and the floor wiring are covered.
  The test rows put an ended line on a later page,
  and drive the pair's push and pull and the board's push with a floor in place.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
