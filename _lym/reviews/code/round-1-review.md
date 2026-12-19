---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/fabric.go:98
    summary: The SyncOptions.Context field doc still says only a pull's or push's pause admission goes through the carried gate, but Fabric.Pull now also builds its code, records and reader handles on that context, so its fetches and probes wait there too.
    fix: "In internal/fabricengine/fabric.go, change the first line of the SyncOptions.Context doc to say the field carries the network gate that a pull's or push's pause admission goes through, and that a pull's remote calls go through too, ahead of the installed gate. Keep the two lines that follow it unchanged."
---

### [LOW] SyncOptions.Context doc understates what a pull sends through the carried gate

**Location:** `internal/fabricengine/fabric.go:98`

**Issue:** The field doc reads "Context carries the network gate a pull's or push's pause admission goes through, ahead of the installed gate."
After this diff, `Fabric.Pull` rebuilds `f.code` and `f.records` with `gitrepo.NewContext` and sets `reader.network` from `opts.Context` (`internal/fabricengine/pull.go:194-201`, `:209`).
So every warp fetch, weft fetch and transport probe of a pull now waits at that gate, not only the replay's admission.
The `Pull` doc says so, but the field's own doc does not, and a caller deciding whether to set the field reads the field.

## Rejected

- code-scope's finding that the gone-pair reconcile's teardown is not gated (`internal/battencli/readopt.go:77-81`): rejected. `teardownEnded` builds its request with `Local: true` (`internal/pairteardown/originseams.go:170`). By `internal/pairteardown/teardown.go:65` and `:448`, a local removal has no origin step and never touches the board. So the teardown makes no network call for the pass's gate to hold, and the `docs/overview.md` line about holding the gone-pair reconcile is accurate.

## Notes

The forks ran on the handler's reading. Before they did, the handler ran `lym gate test --tier 1 ./internal/battencli ./internal/pairteardown -- -run 'TestPassNetworkGate|TestRemoveBenchPairs|TestLandDeps' -count=1`, and it passed: 30 tests, none failed.
That covers the three new `TestPassNetworkGate` rows and the new `held` assertion in `TestRemoveBenchPairs`.
The change description says they were not run before the hand-off. That was true when it was written, and it is no finding, since the rubric's changed-tests-left-unrun list is `none`.

Answers to each focus entry:

- **Land pull:** every remote call reaches the carried gate. The weft fetch (`f.records.Fetch`), `PullWeft` (`f.records.Pull`), the warp fetch, and the transport probe through `reader.repo` all use carried handles. The replay admission goes through `AdmitContext(env.sync.callContext())`. `env.fabric` is the carried copy, because `runPull` runs on it, and `pullRead.f` is that copy too. The one exception is the `newSnapshotReader("", nil)` in `weftAnchorStopBeforePull`, which only `fastForwardWeft` reaches and which reads upstream locally.
- **Other users of the seams:** a nil `SyncOptions.Context` yields the background, and `AdmitContext(Background)` behaves exactly as `Admit` did (`internal/pauserecord/hold.go:516-519`). So the FastForward flow at `parenttips.go:403` is unchanged.
- **Gone-pair reconcile:** the ls-remote, `FetchUnderHeldRemoteRefs` and `HoldRemoteRefs` calls all go through `reader.repo` on the reader `originjudge.go:26` carries. The comment on the field matches the code.
- **Review fetch, archive and the contexts left as they were:** one carried handle serves both `FetchDefaultBranch`'s default-branch lookup and its fetch. `ArchiveOwnerTips` gates through `reader.network`. `RemoveOrphanPair`'s only production caller passes the background (`internal/beamcli/dobbydeps.go:751`), and beamcli runs in its own process. Both are right for those callers.
- **Change description and docs:** the held-calls claims match the code. The claim that the teardown lock is held during the archive also holds, since `archiveOwnerPair` takes it.
