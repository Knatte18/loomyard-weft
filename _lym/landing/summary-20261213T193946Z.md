# Retry a task start whose board push a held board lock deferred

When the dobby starts a released task, the first pass's catch-up registers this machine on the board.
If another board write holds the board lock through both of that write's push attempts,
the write fails with "a held board lock deferred the push of the commit, and the board is still ahead of origin".
The dobby read that as a refused start and posted a notice, after which someone had to run `lym board sync` and start the task again by hand.
The failure is transient and its fix is mechanical, so the dobby now does both steps itself.

## What changes

- `boardengine` declares `ErrPushDeferred`.
  A board write other than a claim whose push stays deferred after its retry returns an error wrapping it, with unchanged text.
- `battencli`'s `passExitCode` maps a catch-up refusal wrapping `ErrPushDeferred` to a new exit code,
  `dobbyengine.PassExitBoardPushDeferred` (83).
  Before this change the exit was `PassExitCatchUpRefused` (81).
- `dobbyengine` answers the first such exit of a first pass for a board entry by calling a new seam, `Deps.SyncBoard`,
  which the hub wiring sets to `boardengine.SpawnSync`.
  It then records `StartState.BoardSynced` with no backoff and logs one line.
  The next tick starts the task again, and no notice goes out.
- A second such exit for the same entry is a refused start, with the usual notice and backoff.
  So is one on a dobby with no `SyncBoard`.
  A pass that claims the task clears the start record, `BoardSynced` included.
  An entry change resets it too.
- For a continue pass of a run, the new code counts as no failing pass and owes the catch-up, as `PassExitCatchUpRefused` does.

## Design decisions

- The sync is spawned rather than run in the tick.
  `boardengine.Sync` waits on the push lock with no bound, which would stall every other step of the dobby's tick.
  The retry's own catch-up pulls and pushes the board as well, so the retry still goes through if the spawned sync has not finished.
- `BoardSynced` lives in the persisted start record rather than in memory.
  This way a dobby restart between the two exits does not grant a second silent retry.

## Tests

- `TestStartReady_RefusalsAndBackoff` gains a case where a deferred-push first pass syncs once and starts again with no notice.
  In the same case, a second deferred-push exit sends one notice and leaves a backoff.
  It also gains a row where a deferred-push exit with no `SyncBoard` is a refused start.
- `TestPassExitCode` gains a row mapping a wrapped `ErrPushDeferred` catch-up refusal to 83.
- The `afterOwnerPush` table checks that the refused owner write wraps `ErrPushDeferred`.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
