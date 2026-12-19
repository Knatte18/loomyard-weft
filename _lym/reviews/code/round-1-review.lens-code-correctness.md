```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I stepped through each function and branch the diff adds or changes, using concrete inputs.

**Cases run:**
- `Fabric.Pull` / `carrying`:
  - With a nil `opts.Context`, `carrying` returns `f` itself and behaviour is as before. Correct.
  - With `context.Background()`, which is what a pass in a process of its own gets, the handles are rebuilt with `gitrepo.NewContext(Background)`. Their `callContext` gives the background, so calls use the process's installed gate, the same as before. Correct.
  - With a cancelled gated context and a live pause, the warp fetch is stopped at the gate. `readWarpFetch` then sets `FetchErr` through `withTransportCause`. The probe's error is a cancel, not a transport failure, so only the fetch error is kept. That becomes `PartialPullError{Err}`, whose `Unwrap` reaches `context.Canceled`. Correct.
  - `Open` builds `code` and `records` as plain `reader.repo(path)` handles (`fabric.go:60-61`), so the copies `carrying` makes lose nothing (no git-dir args). The copied `own` and `host` pointers are only shared, and Pull does not mutate `hostMerge`. Correct.
- `runPull`: `reader.network` is set before `runRule`, so every `reader.repo` handle carries the context: the warp fetch, the transport probe and the ended-set reads. Correct.
- `lockWeftForReplay(ctx)`:
  - If `AdmitContext` fails, it returns before any lock is taken, wrapped with `%w`. Correct.
  - In `runRecordsReplay` that error has no conflict or dirty class. `PullVerdict`'s default branch turns it into `WeftErr` (`internal/fabriccore/pull.go:458`), so the cancel is returned and not misreported as a records stop. Correct.
  - With a nil `SyncOptions.Context`, `callContext` gives the background, and `AdmitContext(Background)` is what `Admit` did before (`pauserecord/hold.go:516-519`). Correct.
  - For the FastForward flow that also reaches `runRecordsReplay` (`parenttips.go:403`), nothing changes when no context is set. Correct.
- `FetchDefaultBranch(ctx, l)`:
  - One carried handle now serves both the default-branch lookup, including `remoteDefaultBranch`'s query to origin, and the fetch. Correct.
  - A cancel in `wire` is logged as a failed fetch and wiring goes on, the same handling as any other fetch failure. The pass is cancelled anyway. Correct.
- `ReconcileOptions.Context` → `reconcileReader.reader`:
  - The ls-remote, `FetchUnderHeldRemoteRefs` and `HoldRemoteRefs` calls go through `reader.repo`, so they are all carried.
  - A cancel is not a transport failure, so it is not retried; it comes back as the reconcile's error.
  - A nil Context gives plain handles. Correct.
- `hubReadoptSeams.Reconcile`: the copied options get `Context = network()`, read at call time, so the gate `gateNetworkCalls` sets later is picked up. Correct.
- `ArchiveOwnerTips(ctx, …)`:
  - A nil ctx leaves `reader.network` nil and keeps plain handles. Correct.
  - A carried ctx gates each push. `gitexec` replaces ctx with the deadline context before running git (`gitexec.go:410-412`), so a cancelled row context does not kill a push already running. Correct.
- `RemoveBenchPairs(ctx, network, …)`: the archive takes `network` and the teardowns take `ctx`. A cancel at the gate returns the archive error and the pair stays standing for a retry. Correct.
- `RemoveOrphanPair`: it passes its own `ctx`. Its only production caller passes `context.Background()` (`beamcli/dobbydeps.go:751`), so behaviour is unchanged. Correct.
- `landDeps(…, network)`: `network` is read only inside `Pull`. The one caller that passes nil (`land_test.go`) only calls `ChildLanded`, so nothing dereferences the nil. Correct.
- `heldNetworkContext` / `TestRemoveBenchPairs`: the first gate `Sleep` sets `held` and lifts the pause, and the assertion checks `held`. The run is synchronous, so no data race. The tier-1 gate run in the parent passed. Correct.
- New `TestPassNetworkGate` rows: each reaches a gated call with a cancelled context: the warp fetch, the default-branch lookup or fetch, and the remote-refs admission or ls-remote. Each checks for `context.Canceled`. They passed in the parent's tier-1 run. Correct.

**Findings:** none.

No throwaway repositories created.

Tool calls:
1. `internal/fabriccore/pull.go` lines 285–330, and a grep: to see how the pull rule answers a failed records replay. My context lacked the rule's replay branch.
2. A grep of `fabric.go` and `open*.go` for how the handles are built: to confirm `carrying` drops no git-dir args. My context lacked `Open`'s handle construction.
3. `internal/fabriccore/pull.go` lines 425–465, and a grep: to see `PullVerdict`'s mapping of a failed replay. My context lacked the verdict's default branch.
