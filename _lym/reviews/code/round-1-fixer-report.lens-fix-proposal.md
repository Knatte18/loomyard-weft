```yaml
lens: fix-proposal
outcome: reported
```

Task: check whether the review's proposals that were fixed as proposed (F2, F4, F5) are wrong or break anything.

**LOW** — `internal/boardengine/ownerset.go`, the new `startBoardPusher()` call in `pushOwnerCommit`'s cancel branch.

The F2 proposal rests on "its own gate defers under a pause", which holds only for a hub-wide pause, not a pause of the run.

- **Case:** `lym tender pause <slug>` holds an in-process pass at the `PushRecorded` admission, then the pass is cancelled. `SpawnSync` starts `lym loom pusher --board`. That pusher is hub-scoped and held under the empty slug (`internal/tendercli/doc.go:96`), and only a hub entry holds it (`internal/tendercli/gate.go:30`).
- **Effect:** it pushes the owner, claim or registration commit at once, while the run is still paused. The change description says a pause holds these calls under the run's slug.
- **Weight:** any other board write's push would carry the same commit, and the deferred-claim path already behaves this way. Accepting it is reasonable, but the fixer-report should not repeat that the pusher defers under the pause.

F4: no finding. `runs` is a valid single word under the final-summary spec, and the validator accepted it.

F5: no finding. The new comment matches what the test asserts.

Tool calls:
1. Grep of `internal/pauserecord` for how a gate is covered, because my context lacked the hub-scope coverage rule.
2. Grep of the stencils and specs for "Blast radius", because my context lacked the allowed values.
3. Grep of `covering` and `HubScope` in `pauserecord` and `tendercli`, because call 1 did not show the hub-scope rule.
