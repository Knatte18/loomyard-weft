## Goal

```markdown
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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-ed7e9e -->
- Ruled by arbiter on 2026-12-19, on finding F3, at round 1 at Code-Bouncer of run dobby-pass-gate-remaining-calls: Narrow the move (option b), since the board entry asks for the earlier gate only for an in-process pass. In armAt (internal/battencli/arm.go), call gateNetworkCalls ahead of the start only when c.inProcess != nil. Restore the gateNetworkCalls call at the top of wire (internal/battencli/wire.go) so a pass in a process of its own moves its process gate only once its start is past its refusals, as before the change. Keep both files at or under their file-length ratchet entries, and update the change description's line saying that a pass in a process of its own moves its gate at the earlier point.
<!-- /lym:ruling arbiter-r1-ed7e9e -->
