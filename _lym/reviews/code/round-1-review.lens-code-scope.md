```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points.

**Decisions** (the decision record alone is the answer key. Its `## Goal` holds the board entry, and it has no `Added after Discussion` entries.)
- G1: the Land row's pull through `Fabric.Pull` carries the pass's `networkContext()`. The admission goes through `pauserecord.AdmitContext` on the options' context, and the handles are built with `gitrepo.NewContext`.
- G2: a review's default-branch fetch carries the pass's `networkContext()`.
- G3: the bench pairs' archive pushes at teardown carry the pass's `networkContext()`.
- G4: the origin reconcile of a run whose pair is gone carries the pass's `networkContext()`.
- G5: re-check each call's path before starting. This is a process step with no code change of its own.

**Changes → decision**
- C1: `fabricengine` `Pull`/`carrying`, `runPull`'s `reader.network`, `lockWeftForReplay(ctx)` with `AdmitContext`, and the `runRecordsReplay` call with `env.sync.callContext()`. Builds G1.
- C2: the `battencli` `landDeps` `network` parameter, its use in `wire.go`, `land_test.go` and `landpull_integration_test.go`. Builds G1; the test edits are forced by the signature change.
- C3: `FetchDefaultBranch(ctx, …)`, the split of `originDefaultRef` (forced, so one carried handle serves both the read and the fetch), its call in `wire.go`, and `broadflows_test.go`. Builds G2; the split and the test edit are forced.
- C4: `ArchiveOwnerTips(ctx, …)`, the `RemoveBenchPairs(ctx, network, …)` parameter, its call in `wire.go`, and `leftover_integration_test.go` (`heldNetworkContext` plus the new assertion). Builds G3.
  The `RemoveOrphanPair` and `beamcli` `ownerarchive.go` callers are forced by the new `ArchiveOwnerTips` signature.
- C5: the `ReconcileOptions.Context` field, `reader.network` in `originjudge.go`, and `hubReadoptSeams` setting `gated.Context = network()`. Builds G4.
- C6: `passgate_integration_test.go` gains three rows. Forced test coverage of G1, G2 and G4.
- C7: `docs/overview.md` gains two lines. A forced doc edit for G1–G4.

**Decision → changes**
- G1: C1, C2, C6
- G2: C3, C6
- G3: C4
- G4: C5, C6 (see finding 1)
- G5: no diff change, as expected. The summary's `## Not covered` list is evidence that the re-check was done.

No change in the diff traces to no decision, and no commit carries a `Pattern-Departure:` trailer.

**Findings**

1. LOW · scope · `internal/battencli/readopt.go:77-81`
   - Summary: G4 gates the gone-pair reconcile's reads of origin, but not the teardown it runs through `teardown.OriginSeams`.
     That seam's `teardownEnded` calls `t.Run(context.Background(), …)`, so a teardown the reconcile starts for an ended run carries no pass gate.
     `docs/overview.md` says the pause "holds the origin reconcile of a run whose pair is gone too", with no exception.
     The change description lists these teardown steps under `## Not covered`, but only as part of "an ended run's reconcile", without saying that this narrows G4.
   - Evidence: `internal/pairteardown/originseams.go:155-157` and `:181`; `internal/fabricengine/originreconcileended.go:122`; the diff at `internal/battencli/readopt.go:77-81`.
   - Caveat: the request is `Local: true`. I did not check whether that teardown makes any remote call (a snapshot tag push, for example) for a pair that is already absent. If it makes none, this finding drops to a wording fix in `docs/overview.md`.

**Tool calls**
1. `grep` over `reconcileEnded`, `OriginSeams` and `HubSeamOptions`: to learn which seams the gone-pair reconcile reaches. The manifest stopped at `ReconcileOrigin`.
2. `sed` of `internal/pairteardown/originseams.go:152-200`: to see what context the `Teardown` seam runs under. The manifest did not include it.

I created no throwaway repository.
