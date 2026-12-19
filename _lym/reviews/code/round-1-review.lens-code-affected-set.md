```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed signature, behaviour and doc, I traced what calls, reads, asserts or describes it, to find any member the diff leaves wrong.

**Per change, the set found:**

- **`fabricengine.FetchDefaultBranch(ctx, l)` (new `ctx` parameter).** Callers: `internal/battencli/wire.go:1130`, `internal/fabricengine/broadflows_test.go:181` and the new row at `internal/battencli/passgate_integration_test.go:188`. All three are updated. The research docs that name it are measurement reports, which are exempt from staying current. Covered.
- **`fabricengine.ArchiveOwnerTips(ctx, hubPath, pairs)`.** Callers: `internal/beamcli/ownerarchive.go:54` (background), `internal/pairteardown/leftover.go:82` (row ctx) and `leftover.go:140` (network ctx). All are updated. Covered.
- **`pairteardown.RemoveBenchPairs(ctx, network, …)`.** Callers: `internal/battencli/wire.go:1193`, plus both calls at `internal/pairteardown/leftover_integration_test.go:345` and `:378`. All are updated, and the doc line on the function names both contexts. Covered.
- **`battencli.landDeps(…, network)`.** Callers: `wire.go:1204`, `land_test.go:64` (nil, and `ChildLanded` never calls it), `landpull_integration_test.go:93` and `passgate_integration_test.go:183`. Covered.
- **`hubReadoptSeams` Reconcile now reads `network`.** Callers: `arm.go:327` (`c.networkContext`), `readoptflow_integration_test.go:72` and `:325` (`context.Background`), and the new passgate row. The doc comment at `readopt.go:86` is updated. Covered.
- **`Fabric.lockWeftForReplay(ctx)`.** Its one caller is `runners.go:418`. `env.sync` is set by `pull.go:211` and `parenttips.go:403`. A nil `SyncOptions.Context` turns into the background through `callContext`, and `AdmitContext(Background)` is what `Admit` does (`pauserecord/hold.go:516-519`). So callers that leave `Context` unset behave as before. Covered.
- **`Fabric.Pull` honouring `opts.Context` on its handles.** No caller of `Fabric.Pull` other than `internal/battencli/land.go:115` sets `Context`. `internal/fabriccli/weft_verbs.go:382` uses `EnvSyncOptions` and is unchanged. The `Pull` doc is updated. The field doc that describes the option is not (finding 1). Partly covered.
- **`ReconcileOptions.Context` (new field).** Its doc is at `originreconcile.go:35-36` and its one reader is `originjudge.go:26`. No other writer sets it. Covered.
- **`docs/overview.md` (pass gate passage).** It is updated at lines 2313-2314. The rule document `pattern/PATTERN-gitrepo-client-boundary.md:127` ("passes the pause gate its handle's context carries, else the process's") agrees with the new handle behaviour. The background `pattern/PATTERN-pair-remote.md:70` is unaffected. Covered.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.
- **Commit messages and departures.** The one commit, `fc14f99`, carries no `Pattern-Departure:` or `Loosened-Check:` trailer. No loosened check appears in the touched tests, so none is required.

**Findings**

1. LOW · consistency · `internal/fabricengine/fabric.go:98-100`
   - **Summary:** The doc of `SyncOptions.Context` still says it carries only "the network gate a pull's or push's pause admission goes through". After this diff, `Fabric.Pull` also builds its code and records handles and its reader's handles on that context. A pull's fetches and probes now wait at that gate too, and the field doc leaves that out.
   - **Evidence:** `internal/fabricengine/fabric.go:98` against `internal/fabricengine/pull.go:182-183,194-201,209`.

No throwaway repositories were created.

Tool calls:
1. Repo-wide grep for callers of each changed signature, and for `.md` files naming them. My context lacked a callers search outside the packages I had read.
2. Grep for `Fabric.Pull` callers that set `Context`, and for `docs/overview.md` gate passages. This checks who the `Pull` behaviour change reaches.
3. Grep of `pattern/`, `PATTERN.md` and `docs` for files describing the carried gate. My context lacked the rule documents that cover it.
4. The gate lines of `pattern/PATTERN-pair-remote.md` and `pattern/PATTERN-gitrepo-client-boundary.md`, to check them against the new behaviour.
5. `parenttips.go:395-405` and the `FastForward` callers, to see the other flow that reaches `lockWeftForReplay`.
