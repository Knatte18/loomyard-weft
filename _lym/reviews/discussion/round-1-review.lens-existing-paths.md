```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that already write or read the state each decision touches.

Paths traced, per decision:

- D6 batch flow, member entry writer: the only writer of a queue entry in landingshed is `Finalize.joinQueue`, which is unexported and runs inside `Finalize.Run`. A flow that writes the member through it needs a second Finalize, which D6's rationale rules out. The only other writer is `landingqueue.Store.Join`. **Breaks** as worded.
- D6 batch flow, the leader's `MemberDeps`: the only production filler is `loomcli`'s `memberLandingDeps`, which builds a whole member `Deps` (seed, parent lock, shuttle runner, reconciler). `gatherBatch` and `takeBatch` take no batch while `MemberDeps` is nil. **Breaks**: the record does not say what fills it in an external landingshed flow.
- D6 batch flow, liveness: `landingqueue.Store.Live` calls `parentlock.ProcessAlive` only when `Store.Alive` is nil, and `Prune` drops a dead owner's entry. The flows' shared builder fills an always-true `Alive`. **Breaks**: with that builder, the liveness claim is never exercised.
- D6 batch flow, after landing: a member's entry keeps its landed outcome "until its own run reads it". No member Finalize runs, so the member's own landing bookkeeping never happens and the entry stays. **Survives** for the prefix assertion only; the record does not say which end state the flow asserts for the member.
- D4 against the D6 flows' Deps builder: `finalize_integration_test.go`'s `newFinalizeAt` builds on `landingshed.NewTestDeps`, which is `newTestDeps` in `publish_test.go`. That builder fills an always-alive `parentlock.Store`, a fixed `TaskHead` and hand `ReadParentTips`. Those are stand-ins D4 deletes. **Breaks**: deleting them breaks the flows' starting point, and keeping them puts module stand-ins in new flows.
- D6 "no stand-in in `Deps.Shuttle`": `newFinalizeAt` sets `deps.Shuttle` from a `*shedfake.MergeShuttle` parameter, and `envkit.LandingDeps` sets `Shuttle: &shedfake.MergeShuttle{}`. **Survives** only if the new flows use neither builder for Shuttle; the record does not name the builder they use.
- D8 cost read: `runReport` folds the `PackageCosts` of every kept record of the slug into `latest`, carried records included. `--no-carry` gives a fresh record. **Survives**.
- D9 per-package `-out`: `runRedundancy` splices only into an existing file, so one new file per package writes whole. **Survives**.
- Constraint on `envkit.LandingDeps`: it builds `landingshed.Deps` with its own `MemberDeps` closure. **Survives** while no `Deps` field changes.

Findings:

1. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md` D6, the landingshed batch flow, and D4.
   Summary: the batch and local-landing flows need a `Deps` that no decision provides. Every existing source of one is ruled out by the record itself:
   - The flows' current builder, `landingshed.NewTestDeps` (`newTestDeps`), carries the always-alive `parentlock.Store` and fixed git closures that D4 deletes. Its always-true `Alive` would also make the `ProcessAlive` liveness claim vacuous.
   - The leader takes no batch without `Deps.MemberDeps`, whose only production filler is `loomcli`'s `memberLandingDeps`.
   - "landingshed's queue writer" is the unexported `joinQueue`, reachable only through a second Finalize.

   Fix: name the `Deps` builder the flows use; say whether the flows import `loomcli`'s member wiring or what fills `MemberDeps` without a stand-in; name `landingqueue.Store.Join` as the member entry's writer; settle whether `Store.Alive` stays nil. Then drop the auto-mode assumption.

   Evidence:
   - `internal/landingshed/publish_test.go:92` (always-true `Alive`), `:99` (fixed `TaskHead`)
   - `internal/landingshed/export_test.go:6`
   - `internal/landingshed/finalize_integration_test.go:118-130`
   - `internal/landingshed/finalize_gather.go:43`
   - `internal/landingshed/finalize_queue.go:74-123`
   - `internal/loomcli/landingdeps.go:219`, `:444-467`
   - `internal/landingqueue/queue.go:213-224`, `:270-290`

2. **MEDIUM, design.** Location: D6, the landingshed batch flow.
   Summary: after a batch, the member's entry holds a landed outcome until its own run reads it, and no member Finalize runs. The record does not say what the flow asserts for the member beyond "one prefix", or that the member's own landing bookkeeping is out of the flow.
   Evidence: `internal/landingqueue/queue.go:270-272`; `internal/landingshed/finalize_queue.go:28-29`.

Tool calls:
1. `finalize_gather.go` gather window and `loomcli` `memberLandingDeps`: the manifest held only the `MemberDeps` field, not its gate or its production filler.
2. `finalize_queue.go` upkeep and `joinQueue`, and `landingqueue` `Prune`: the manifest lacked the entry writer and the prune path.
3. `deps.go` Shuttle and `newFinalizeAt`: to see what the existing flows set in `Deps.Shuttle` and which builder they use.
4. Search for `NewTestDeps`: its definition was outside the manifest.
5. Locating `NewTestDeps`, which pointed at `export_test.go`.
6. `newTestDeps` seams in `publish_test.go`: to confirm which stand-ins the flows' builder carries.

I created no throwaway repository.
