# Fold old board-branch history daily, behind fabric.bolt_squash

The board branch gains a commit for every board write and holds more history than any other branch
of the records repository.
A new hub-wide switch, `fabric.bolt_squash`, off by default, lets the prime's dobby fold that history once a day.

## What changes

With the switch on, commits dated before 00:00 UTC seven days ago are folded:
the first squash makes one baseline commit, and later squashes make one commit per day.
Newer commits keep their trees, messages, authors, committers and dates, under new commit ids.
The rewritten branch is force-pushed to origin with a lease on the tip that was read,
and the board checkout then realigns onto it.

With the switch off, nothing rewrites the board branch.

Folding changes what `lym report raddle` reports:

- A removed store added and removed within one folded group, or removed before the baseline, is no longer read.
- Nor is an earlier group's store whose slug a later group removed and filed again;
  the new store takes its filing time.
- Any other store added in a folded day, still on the board or removed, takes that group's commit time
  as its filing time.
  A part's tag committed before that time is no longer counted.
- A store added in the baseline has no filing time, so it counts earlier tags it did not own.

So reported costs and unlanded parts can change, also for stores still on the board.

## Design decisions

- **Only the board branch is rewritten.**
  `main-weft` and the `archive/` tags are left alone.
- **The rule is in `fabriccore`, the git work in `internal/fabricengine/boltsquash.go`.**
  A folded commit carries a `Lym-Bolt-Squash` trailer, so a second squash of the same days finds nothing to do.
- **The rebuild reuses the existing trees** through one `git fast-import` stream, with no rebase and no working tree.
  It is read back and checked against the original chain before the push.
- **No board write lock or push lock is held across the steps before the push.**
  A board write that reaches origin meanwhile makes the lease refuse the push, and a later attempt rebuilds.
- **One gap in the realign is accepted.**
  If the tip that was read is itself folded, a board commit made before the closing pull has no matching commit
  to replay from.
  The board then handles it as an ordinary divergence, which drops no commit.
  This needs a board with no commit for over seven days and a write during the attempt.
- **Who runs it.**
  The prime's dobby tries at its first tick of a new UTC day and retries at most hourly until a squash is pushed
  or there is nothing to fold.
  It runs only where this machine does not read the hub's root as owned elsewhere, and not while the hub is paused.
  A hub with no prime owner lets every machine try, and the lease lets one rewrite through.
- **Record.**
  A `bolt-squash` hub event names the outcome, the folded groups and the old and new tips,
  once for each change of outcome on a day.
- **Disk space.**
  After every successful board realign, with the switch on or off, the reflog entries that hold the old history
  are expired at once, so they are no longer a way back.
  Nothing is pruned here.
  Store compaction removes the objects, and it runs only as part of a pair removal,
  so a machine that removes no pair keeps them.
- **New pattern.**
  `PATTERN-bolt-squash` (`pattern/PATTERN-bolt-squash.md`) binds later changes to the rewrite and the realign:
  only the daily squash rewrites the board branch, the trees are kept and checked, the push is leased,
  and a board checkout realigns onto a rewrite only from its last-held tip's twin or a folded day.
- **Guards loosened.**
  The destructive-call allowlist gains `boltsquash.go` for its one leased push,
  and the `fabricengine` fixture-builder cap rises from 64 to 66 for the flow test over both hub layouts.

## To check by hand

- The squash has not been run against a live records repository.
  Turn `fabric.bolt_squash` on only once every machine of the hub runs a `lym` that realigns onto a squashed
  board branch; an older one sees a plain divergence and skips its board pull.
- Origin must accept a leased force-push of the board ref, or every attempt that reaches the push ends refused.
- The report documents promise reads of removed raddle stores from the board's history, which a squash limits.
  Check the stated limit against the code in `docs/overview.md`, `internal/reportengine/doc.go`,
  the `ComputeRaddle` comment and the `lym report raddle` help.
- The `PATTERN-fabric-boundary` line in `PATTERN.md` now states only the rule on running git.
  It no longer mentions fabric's import limits, which remain in `pattern/PATTERN-fabric-boundary.md`
  under "Fabric isolation".
  Confirm the index still leads someone changing fabric to them.

## Merge danger

**Door:** one-way
**Blast radius:** board

Merging alone rewrites nothing, but a board realign then expires the old reflog entries.
Once the switch is on, reverting this change does not restore the folded history on origin.
