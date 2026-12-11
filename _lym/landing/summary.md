# Realign every Bolt onto a squashed board branch from its last-held tip

Once origin's board branch history is squashed, origin's tip no longer descends from the tip any Bolt holds.
Without this change every Bolt meeting that tip takes the ordinary replay path,
which counts the whole old history as local commits and ends diverged.
This change adds one verdict in `fabriccore` for that case and has the three code paths that meet origin's board branch consult it:
the Bolt pull rule, `JudgeBranch` in the origin reconcile, and the rejected-push retry.

## What changes

- **`gitrepo.Repo.FirstParentChain`** reads a whole first-parent chain, root first.
  Each commit comes with its tree, author name and email, author and committer dates in UTC, and full message.
  It runs `git log -z` with a unit-separated format, so a message can hold any text.
- **Effective days and the squash trailer** (`internal/fabriccore/boltsquashday.go`).
  `EffectiveDays` gives each commit the UTC day of its committer date,
  raised to its predecessor's day and capped at today, reading the chain oldest first.
  `SquashTrailer` reads `Lym-Bolt-Squash: <yyyy-mm-dd>` or `Lym-Bolt-Squash: baseline`.
  `ChainFoldsDay` reports whether a chain has folded a day:
  a commit whose trailer names that day folds it, and a baseline folds every day up to its own effective day.
  The daily squash builds its fold rule on these functions.
- **The realign verdict** (`internal/fabriccore/boltrealign.go`).
  `GatherRealignFacts` takes every value of the board's tracking reflog, newest first.
  It takes the newest value the local head descends from as the last-held tip.
  When origin's tip does not descend from that tip, it also reads:
  - the tip's effective day on its own chain;
  - whether origin's chain holds the tip's twin, a commit with the same tree, message, author and dates;
  - whether origin's chain has folded the tip's day;
  - the local commits past the tip.

  `RealignVerdict` then decides:
  - a head at the last-held tip **moves** onto origin's tip when origin holds the twin or has folded the day;
  - a head past it has its own commits **replayed** from the last-held tip when origin holds the twin;
  - every other case **keeps** the ordinary replay, which ends in the diverged skip as before.
- **The mover** (`internal/fabricengine/boltrealign.go`).
  A realign is a records replay handed an explicit base, the last-held tip.
  `ReplayFacts.Base` makes the replay count the commits past that base and use it as the base of the by-entry merges.
  A head standing at the base is a pick of no commits, so the move is the replay's `reset --keep` onto origin's tip.
  So the move refuses over an uncommitted change in its way exactly as a replay does, and a conflict restores the starting tip.
- **The Bolt pull** asks the new `bolt_realign` field under its locks, once the head and its upstream each hold commits the other lacks.
  A board the verdict places gets its `records_replay` action with `Base` set.
  The ended-set candidates and the diverged wording then use the commits past the last-held tip, not the whole old history.
- **The origin reconcile** reads the realign facts for a Bolt branch that is neither behind nor ahead.
  `JudgeBranch` reads such a branch as `needs_replay`.
  `readOriginEnded` counts only the commits past the last-held tip for it.
  `reconcileRecordsBranch` judges the verdict again under the board write lock and the push lock before it replays.
- **The rejected-push retry** calls `realignOrReplayBoltOntoUpstream` in place of `replayBoltOntoUpstream`.
  Under the locks it already holds, it judges the verdict and realigns, or falls back to the old replay.
  `pushclassified.go` stays at its capped length.

## Design decisions

- The whole reflog is read through `gitrepo.Repo.Reflog`, not through `fabriccore.TrackingValues`.
  The latter stops at the newest push entry,
  so the machine that pushed the squash would find only the squash itself, never the tip it read before that push.
- The reflog values are probed newest first and the walk stops at the first one the head holds.
  The common case therefore costs two or three ancestry checks.
  The chains are read only when origin's tip does not descend from the last-held tip.
- The tracking ref is the one under `refs/remotes/origin/` for the branch HEAD names.
  A detached board HEAD reads no facts and keeps the ordinary path.
- No new branch state: a placed Bolt reads `needs_replay`, the state such a branch had before.
  The new facts travel on `BranchFacts.Realign` to the ended-set read and to the move, which judges again under its locks.
  A Bolt another process already realigned is then level and is left alone.
- A Bolt whose tracking ref keeps no reflog fails the realign read rather than guessing.
  The board stores are non-bare clones, where `core.logAllRefUpdates` defaults to true.
- Expiring the reflog entries once a realign succeeds is not part of this change.
  The daily squash builds it with its reflog expiry.

## Tests

- `TestRealignVerdict` (tier 0) walks a fake board history from reflog values to the verdict.
  Its rows:
  a squash with local commits, replayed from the twin;
  a squash with none and the tip's twin on origin, moved;
  a squash with none and the tip's day folded, moved;
  the squashing machine's own realign, its reflog values ending in its push of the squash;
  an ordinary divergence after an earlier squash, left to the ordinary replay;
  a rollback to an older squashed tip, left diverged;
  and an absent Bolt with commits past the window, left diverged.
- `TestEffectiveDays`, `TestSquashTrailer` and `TestChainFoldsDay` (tier 0) pin the day and trailer rules.
- `TestBoltAndHubPullFlows` gains rows for the realign read, its failure, and the replay with `Base`,
  and a check that the realign carries only the commits past its last-held tip.
- `TestOriginJudge` gains a placed Bolt row.
- `TestFirstParentReads` (tier 1) covers the chain read on a real repository, a signed commit and an invalid tip.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
