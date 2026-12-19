# Carry an in-process pass's gate to its board sync, records push, owner pull and registration

`dobby-pass-gate-remaining-calls` · Task · bug, dobby, tender, batten, board, landing · draft

Depends on: [`dobby-pass-pause-gate`](design-dobby-pass-pause-gate.md), [`dobby-pass-panic-containment`](design-dobby-pass-panic-containment.md), [`dobby-pass-wave-followup-0ae4d0`](design-dobby-pass-wave-followup-0ae4d0.md)

## Seen

An in-process pass carries its own network gate on its context, and its catch-up fetches, Bolt pull, owed pushes, hand-over and verdict fetches go out under it.
The pass's other network calls on its own goroutine still carry no context, so with the dobby installing no gate a pause neither holds nor marks them:

- the driver's board sync through `boardengine.Sync`;
- the hand-back records push in `battenCommitStatusDeps`'s `Push`, through `pairteardown.PushRun`;
- the owner pre-flight's pull in `preflightRunOwner`;
- the machine registration in the catch-up, `registerThisMachine` through `boardengine.RegisterMachine`;
- the board pull and owner claim the start makes before the pass is wired, in `armAt`'s `claimStart`.

## Idea

Pass the pass's `networkContext()` down each path: `pairteardown.RunPush.Context` for the push, a context parameter or `SyncOptions.Context` for the board sync and registration, and set the pass's gate before `claimStart` for an in-process pass.