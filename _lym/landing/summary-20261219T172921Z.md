# Hold a pass's Land pull, review fetch and bench archive under a pause

A pass the dobby runs in its own process carries a network gate on its context,
but four of the pass's network calls still went out under the process's gate, which the dobby does not install.
A pause neither held those calls nor marked them in flight.
They now go out under the pass's gate:

- the Land row's prime pull;
- the fetch of origin's default branch after a review's pair is made;
- the archive tag pushes of the run's bench pairs at teardown;
- the origin reconcile of a run whose task worktree is gone, when the pass re-adopts its pair.

## What changes

- `fabricengine.Fabric.Pull` reads `SyncOptions.Context`.
  With a context set, it rebuilds its code and records handles with `gitrepo.NewContext`, and its reader's handles carry the context too.
  The weft fetch, the warp fetch and their probes of origin therefore wait at the carried gate.
  A weft replay's admission, taken before the push and write locks, goes through `pauserecord.AdmitContext` on the same context.
  A nil context keeps the process's gate.
- `fabricengine.FetchDefaultBranch` and `fabricengine.ArchiveOwnerTips` take a context.
  Every call to origin they make goes through the gate that context carries.
- `fabricengine.ReconcileOptions` gains a `Context` field.
  The reconcile's ls-remote, fetches and remote-refs lock admissions go through the gate it carries.
- `pairteardown.RemoveBenchPairs` takes a network context beside the teardowns' context.
  Only the archive uses the network context.
  The pairs' teardowns keep the row's context, so a cancel of the row still reaches them.
- `battencli` passes the pass's network context to the Land row's pull, the review's default-branch fetch,
  the bench pairs' removal and the gone pair's reconcile.
  A pass in a process of its own passes the background, so those calls keep the process's gate.
- `docs/overview.md` lists the newly held calls.

## Design decisions

- `Fabric.Pull` takes the context through its options, so its other callers keep their signature and carry no gate.
  The carried handles live on a copy of the `Fabric`, so the caller's own handle never changes.
- `ArchiveOwnerTips` takes no admission of its own, as before.
  Each push waits at the gate on its own, while the pair's teardown lock is held, just as it did at the process's gate.
- `RemoveBenchPairs` takes two contexts rather than one.
  The pass's network context is built from the pass's context, not the row's.
  Handing it to the teardowns would drop any cancel or deadline the row adds.

## Not covered

These network calls of an in-process pass still go out under the process's gate:

- the run's origin reconcile when a full pass resumes it, and the `Run-Shed` row's owner check;
- the pair-create row's read of a beam member's task branch on origin;
- the remote steps of a pair teardown that an ended run's reconcile starts through its seams;
- any GitHub call.

## To check by hand

- `TestPassNetworkGate` in `internal/battencli` gains three rows, one each for the Land pull, the default-branch fetch and the gone pair's reconcile.
  A cancelled pass under a live pause must stop each call with `context.Canceled`.
  These rows were not run before the hand-off.
  The Land pull row assumes that a cancelled warp fetch surfaces through `PartialPullError`, since a failed weft fetch is warned past.
- `TestRemoveBenchPairs` in `internal/pairteardown` now asserts that the archive's pushes waited at the network context's gate.
  It was not run before the hand-off either.
- On a dobby with a run in its Land row, pause the run with `lym tender pause <slug>`.
  The pull should show a held line in the dobby's log, and a waiting marker under the run's slug.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine
