# Retry a task start deferred by a held board lock

A task start could fail because another write held the board lock while the start's catch-up pushed its own board write.
The dobby treated this as a refused start and mailed the orch, although a board sync and a second start clear it.
The dobby now does both itself:
it starts the board's background pusher and starts the task again on its next tick, with no notice.
A retry that fails another way is handled as any failing first pass is,
and a second deferred push in a row is a refused start, with the usual notice.

## How it works

- `boardengine.ErrPushDeferred` is a new sentinel for an owner write whose push stays deferred after its retry.
  A run claim never returns it.
  The message still names the way forward (run `lym board sync`, then re-run the verb).
- A `lym batten run` pass whose catch-up hits that error exits with the new `PassExitBoardPushDeferred` (83)
  instead of the general `PassExitCatchUpRefused` (81).
  The dobby counts it as no failing pass.
  On any pass of a claimed run it also owes the catch-up from origin, as the other catch-up exits do.
- A first pass that left no status file is answered through the new `Deps.SyncBoard`, wired to `boardengine.SpawnSync`.
  It does not owe the dobby's catch-up.
  The sync is started, not awaited.
- `StartState.BoardSynced` (`board_synced`) limits this to one retry:
  a first pass of the entry that exits any other way clears it, and a changed entry gets its own retry.
- A nil `SyncBoard`, a sync that does not start, or a start record that cannot be read or written
  leaves the exit a refused start.

The beam-worktree-gone code moves unchanged from `internal/dobbyengine/loop.go` to the new `worktreegone.go`.

## To check

The new tests drive the retry with fake passes and a fake board sync;
none of them holds a real board lock.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
