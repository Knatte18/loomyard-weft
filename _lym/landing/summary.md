# Hold four more network calls of an in-process batten pass under a pause

A pass that the dobby runs in its own process carries a network gate on its context,
so that a pause holds the pass's network calls and marks them in flight.
Some calls did not receive that context, so a pause neither held nor marked them.
These now go through the pass's gate:

- the Land row's pull;
- the fetch of origin's default branch for a review's pair;
- the archive pushes of the bench pairs at teardown;
- the origin reconcile of a run whose pair is gone.

## How the context gets there

- `Fabric.Pull` now honours `SyncOptions.Context`.
  Its remote calls and the pause admission its replay takes go through that gate,
  and fall back to the process's installed gate when the context is nil.
- `fabricengine.ReconcileOptions` gains a `Context` field with the same nil fallback.
- `fabricengine.FetchDefaultBranch` and `fabricengine.ArchiveOwnerTips` now take a context.
  The beam owner archive passes `context.Background()`, which carries no gate of its own.
- `pairteardown.RemoveBenchPairs` takes a second context, `network`, for the archive's calls to origin.
  The teardowns themselves still run under `ctx`.

`docs/overview.md` lists the four calls among those a pause holds.

## Merge danger

**Door:** two-way
**Blast radius:** batten
