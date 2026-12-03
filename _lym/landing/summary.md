# fabricengine: one shared runner per action kind

Fabric's verbs used to run their action lists through runner maps of their own.
Each verb had a steps struct whose fields the runners wrote and a later read copied back into the snapshot,
and `ActionRefDelete` alone had ten runners owned by different verbs.
This change puts one runner per `fabriccore` action kind in a registry in `internal/fabricengine/runners.go`.
These verbs now pass it to `runRule`:

- prune, cleanup and its remote-warp sweep;
- the pending-teardown settle and the ended-run teardowns of origin reconcile;
- the teardown child and its owed tag pushes, and the task-branch discard;
- checkout, remove, reconcile, takeover and its landing, add and clone.

## What changed

- **Action fields carry every input.**
  An action now holds every input its runner needs as fields the core sets.
  Where two verbs needed one kind to behave differently, the difference became a field: `Owner`, `Dirt`, `Undo`, `Local`, `Slug`, `Force`, `Fallback`, `Parent`, `LandedOn`, `Tag`, the teardown `Job` and others.
- **Produced facts replace runner state.**
  What a runner learns, such as a created branch, a lost lease, a gate refusal, swept links or the teardown child's report, comes back on the outcome as `fabriccore.Produced`.
  Rules, inverse actions and verb results read it there, so the steps structs, `keepingFirstError` and the fact fields that only carried runner state are gone.
  A verb's error now comes from its outcomes, through `FirstFailure`, `LastFailure` or a rule's own function such as `RemovalFailure`.
- **Destructive runners live in `destroy.go`.**
  Every destructive runner is there.
  `Owner` and `Dirt` map to the gate's ownership and dirtiness declarations, and an action naming neither is refused.
  A run keeps the token of each path and branch it creates in `createdTokens`, so an undo declares `OwnedCreated` and presents that token.
- **Unchanged: what a verb leaves.**
  Mutation entries, refusal classes, sentinels, locks, archive-before-teardown, push order and housekeeping stay the same.
  Git commands and some error wording changed.
  The verbs not listed above keep their runner maps and `keepingLastError` until a later change moves them.

The engine and core `doc.go` files and `PATTERN-fabric-core` describe the registry and the produced facts.
The destruction gate's broad test is unchanged and still covers containment, ownership, dirtiness and force through the verbs that destroy.

Known differences in detail:

- Reconcile and add find the records repository through the hub rather than the walked pair's layout; within one hub both name the same repository.
- A reused records worktree that lacks its lock directory now gets a `KindDirCreated` entry when add restores it.
- A failed rollback prune in add no longer fails its outcome; the add's error is unchanged.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
