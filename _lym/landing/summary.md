# Realign a Bolt onto a squashed board branch from its last-held tip

When origin's board branch is squashed, its tip no longer descends from the tip a Bolt last held.
Today every such Bolt ends in `BoltSkipDiverged`.
This change adds one `fabriccore` verdict for that case and moves or replays the Bolt onto origin's squashed tip.
It drops no local commit.

## What changes

The three judges that meet the board branch's origin now consult the verdict:

- the Bolt pull rule in `internal/fabriccore/boltpull.go`, run from `fabricengine.Bolt.Pull`;
- `fabriccore.JudgeBranch` in the origin reconcile, for the Bolt, which reads `needs_replay` when the verdict places the branch;
- the rejected-push retry `retryBoltPush`, through `realignOrReplayBoltOntoUpstream`.

The verdict, `RealignVerdict` in `internal/fabriccore/boltrealign.go`, has three outcomes:

- **Move.** The local head is the last-held tip, and origin's first-parent chain holds that tip's twin or has folded its effective day.
  The branch moves onto origin's tip.
- **Replay.** The head is past the last-held tip, and origin's chain holds the tip's twin.
  The commits past the tip are replayed onto origin's tip through the existing Bolt replayers, with the tip as the explicit base.
  The ended set covers those commits only.
- **Keep.** Every other case keeps today's path, including `BoltSkipDiverged` with its way forward.
  So does an origin tip that descends from the last-held tip.

A twin is a commit with the same tree, message, author and dates, whatever its SHA and parents.

The last-held tip is the newest value of the tracking ref's reflog that the local head descends from or equals.
The engine reads every value through `gitrepo.Repo.Reflog`, not through `fabriccore.TrackingValues`.
`TrackingValues` stops at the push entry that `recordLandedPush` writes, so the machine that pushed the squash would lose the tip it held before that push.

The mover, `realignBolt` in the new `internal/fabricengine/boltrealign.go`, runs under the board write lock and the repository's push lock.
It judges the verdict again under them, so a Bolt another process already realigned is left alone.
The new file holds the retry's consult and the mover because `cmd/lym/filelength_test.go` caps `pushclassified.go` at its length.
A replay conflict restores the starting tip or sets a commit aside under a `set-aside/` tag, as the replay does today.

### Supporting pieces

- `internal/fabriccore/boltsquashday.go` holds the pure rules the verdict reads:
  - `EffectiveDays` gives each commit its UTC committer day, raised to its predecessor's effective day and capped at today, the chain read root first.
  - `SquashTrailer` reads the `Lym-Bolt-Squash: <yyyy-mm-dd>` and `Lym-Bolt-Squash: baseline` trailers.
  - `ChainFoldsDay` says whether a chain has folded a day. A baseline commit folds every day up to its own effective day.
- `GatherRealignFacts` fills the snapshot through four injected reads, so `fabriccore` stays free of git and I/O.
- `gitrepo` gains `AncestorSHAs`, which answers which of many commits a tip holds in one `git rev-list`,
  and `FirstParentChain`, which returns each first-parent commit's tree, author, dates and message.
  Both are pinned in `cmd/lym/gitrepoboundary_test.go`.
- `Action.Base` on a board records replay now names the commit a realign counts and applies the local commits from.
  The origin reconcile counts a realigned Bolt's ended set and a conflict stop's commits from that base.

## Bounds

The verdict never drops a local commit:

- A rollback of origin to an older squashed tip holds no twin of a newer last-held tip and has not folded its day, so it stays diverged.
- A Bolt absent past git's reflog expiry that holds commits it never pushed has no twin to replay onto, and stays diverged.
  Once a fetch moves the tracking ref past the last-held tip, gc drops that reflog entry after 30 days by default.
- The step that expires a Bolt's reflog entries after a successful realign is not part of this change.

## Tests

- Tier0 table tests in `fabriccore` pin the verdict:
  - a squash with local commits, replayed from the twin;
  - a squash with none and the tip's twin on origin, moved;
  - a squash with none and the tip's day folded, moved;
  - the squashing machine's own realign, its reflog values ending in its push of the squash;
  - an ordinary divergence after an earlier squash, left to today's replay;
  - a rollback to an older squashed tip, left diverged;
  - an absent Bolt with commits past the window, left diverged.
- Further tier0 rows cover `EffectiveDays`, `SquashTrailer` and `ChainFoldsDay`.
- `internal/gitrepo` has tests for `AncestorSHAs` and `FirstParentChain`.
- `broadreconcile_test.go` adds an origin reconcile case.

## To check by hand

- No engine-level test drives a realign through the Bolt pull or the push retry end to end.
  The verdict and the reconcile are covered, and the mover is exercised only through the reconcile case in `internal/fabricengine/broadreconcile_test.go`.
- `GatherRealignFacts` in `internal/fabriccore/boltrealign.go` reads the whole ancestry of the head.
  Whenever a last-held tip is found and origin's tip does not descend from it, it also reads both whole first-parent chains, messages included.
  That happens on every call, whatever the head is, including while the verdict keeps the diverged path.
  Check that this cost is acceptable on a long board branch.
  The doc comment on `GatherRealignFacts` limits the chain reads to a head at the tip, which the code does not;
  only the effective-day and folded-day computation is so limited.
- No regression check ran for this change.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
