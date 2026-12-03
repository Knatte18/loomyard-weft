# dobby: a detached code worktree no longer stalls the hub's catch-up

A run whose code worktree had a detached HEAD failed the dobby's catch-up from origin on that run's push,
and the dobby then scheduled nothing for the whole hub until the branch was checked out again.
The catch-up now leaves that run waiting, reports it once and goes on with the rest.

Closes #376

## What changes

- `dobbyengine.CatchUp` neither pushes nor hands over a run whose code worktree is detached.
  It lists the run in the new `CatchUpReport.Detached`, and the catch-up does not fail on it.
- The dobby's own notice, and the one a `lym batten run` pass or `lym adopt` posts to the run's parent,
  name the detached worktree and the way forward: check the task branch out again.
  A later push of the run then sends what it owes.
- A beam dobby with a hand-over waiting on a detached worktree stays up and retries at each probe tick.
  A detached run that this machine owns does not keep it up.
- Outside a beam's own hand-over, checking the branch out owes no catch-up by itself.
  A waiting hand-over then goes through `lym batten run <slug>` or a later catch-up, such as after a dobby restart.
- A `lym batten run` pass tells the run's parent of a detach, including a pass the dobby schedules without a catch-up.
  The catch-up of `lym adopt` does the same.
- The orch role and both darn make-change fragments now say that measuring an older commit never detaches HEAD
  in the run's code worktree; the checkout is a separate worktree outside it, made by the parent.

## Design decisions

- Only a detach that lym did not make counts: a detached HEAD with a detach marker is handled as before.
  The new `fabricengine.ReadHeadDetached` reads the HEAD and the marker without running a status.
- The dobby, `lym batten run` and `lym adopt` share one notice per detach through `CatchUpDeps.NoticeDetachOnce`,
  backed by a file in the run's scratch directory.
  Only a notice that went out is recorded.
  A pass that finds the run no longer detached, or a dobby catch-up that stops listing it, removes the record.
- A failure to post or record the notice is logged and fails neither the pass nor the catch-up.
- The `adoptcli` tests now seed a Claude login in a home of their own,
  because an adopt on `auto` refuses when no logged-in account is registered.

## To check by hand

- Confirm that a run detached by hand while the dobby owes no catch-up is told to its parent once by its own pass,
  through `catchUpRun` or `noticeContinuePassDetach` in `internal/battencli/catchup.go`.
- The notice from the catch-up of `lym adopt` (`internal/adoptcli/deps.go`) has no test of its own.

## Merge danger

**Door:** two-way
**Blast radius:** hub
