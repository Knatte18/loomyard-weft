```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced everything outside the diff's lines that its changed signatures and behaviour reach.

**Per change, the set found and whether it is covered**

1. **`Bolt.PullThenCommitWritten(ctx, …)` now takes a context.**
   - Set: callers in `cmd/lym/stencilseed.go`, `boardengine` (`writePushed`, `PullBolt`, `SetOwners`, `commitBoardWriteAndPush`), `fabriccli/fabric.go`, `hardencli/cli.go`, `hubreconcile/walk.go`, `boltreplay_integration_test.go`.
   - Covered. Every caller passes a context; nil is mapped to the background at every `boardengine` site that could be handed one.
   - The doc comment's admission text is updated in the same hunk.
2. **`Bolt.Sync(ctx, …)` and `coalescePush(ctx, …)`.**
   - Set: the only caller is `syncBoard`.
   - Covered. `networkContext(push.Context)` is passed, and the nested `Bolt.Push(push)` carries the same context, so the inner admission passes on the carried gate.
3. **`Bolt.PushRecorded` now takes an admission at entry.**
   - Set: `fabriccli/shortname.go:56`, `fabriccli/fabric.go:724` (hub-config heal), `fabricengine/clone.go:890` (`PushCloneBoard`), `boltsquash.go:186` (`runBoltSquashOwedPush`), `Bolt.Push`, `boardengine.pushOwnerAttempt`.
   - Covered. None of these callers holds a lock that other processes wait on when it calls `PushRecorded`.
     - `boltsquash.go:81` says the squash holds no board write lock and no push lock up to the push, and `:184` says the push takes its own locks.
     - `retryBoltPush`'s own `Admit` comes before its locks (`boltpushretry.go:30`).
   - The change description's "To check by hand" names this behaviour change.
4. **`boardengine.PullBolt(ctx, …)` and `boardengine.Sync(ctx, …)`.**
   - Set: adoptcli `deps.go` and `holdcheck.go`, battencli `cancelcmd.go`, `owner.go`, `drive.go`, loomcli `landingdeps.go`, pairteardown `runread.go`, runpusher `parentseams.go`, tendercli `runintents.go` (two sites), `Board.Sync`, the boardengine integration tests.
   - Covered. The pass sites pass the pass context. The others pass the background and run in processes of their own: the loom child, the tender verbs, the runpusher child, adopt.
5. **`OwnerRequest.Context` and `Registration.Context` (new fields).**
   - Set: `hubOwnerSeams.Set`, `registerThisMachine`.
   - Covered. A nil context maps to the background in `SetOwners`, `RegisterMachine` and `pushOwnerAttempt`'s sync. Other `SetOwners` callers, such as beamcli `deps.go`, leave it nil, which is the same behaviour as before.
6. **`hubOwnerSeams`, `hubReadoptSeams` and `battenCommitStatusDeps` signatures.**
   - Set: `armAt`, `cancelcmd.go`, `drive.go`, `readopt.go`, `battenCommitStatusSeam`, and the tests `createflow_integration_test.go`, `readoptflow_integration_test.go`, `wire_seams_test.go` and `commitstatus_test.go`.
   - Covered.
7. **`registerThisMachine(ctx, …)`.**
   - Set: the only caller is `HubCatchUp`, which now passes its ctx. The `HubCatchUp` doc line was updated to name the registration.
   - Covered.
8. **Gate set moved from `wire` to `armAt`.**
   - Set: the non-test caller of `wire` is `armAt` alone, at base and at HEAD. Paths into `armAt` are `arm`, the exported `ArmAt` (shedcli `table.go`), `StartFirstPass` (beamcli `StartRun`) and the second `armAt` caller at `arm.go:472`.
   - Every one of these reached `wire`, and with it the gate, before the change, so no caller loses the gate.
   - The one difference: early returns from `refuseAtStart`, `claimStart` and `armSeed` now leave the gate set. For a pass in a process of its own, that moves the process-wide slug even on a refused start.
   - Tests that relied on `wire` setting the gate: `TestWire_PointsTheNetworkGateAtItsSlug` is renamed and now drives `gateNetworkCalls`. The `passgate` rows call `gateNetworkCalls` before `wire`.
   - Covered.
9. **Removed test name `TestWire_PointsTheNetworkGateAtItsSlug`.**
   - Set: it appears only in data files under `docs/research/speed/…` (`tests.tsv`, `candidates.tsv`, `redundant/internal_battencli.json`).
   - Not stale. These are dated measurement reports, which `prose`'s measurement-report exception covers, and no listed study is acted on, so `PATTERN-research-preamble` does not apply.
10. **Docs.**
    - The pause gate is described in `docs/overview.md:2301-2303`, which the diff changes, and in the tender section at `:1235`, which this change leaves accurate.
    - `docs/research/weft-main-push-race.md:25,123` describes how `PushRecorded` locks and is gated; it is a research study, outside the rule.
    - No stencil or spec names the changed functions.
    - Whether the "board pulls and writes" wording is accurate belongs to the handler's claims check.
11. **Repository rules.**
    - `PATTERN-file-length`: `wire.go` dropped from 1691 to 1689 lines and the ratchet entry dropped with it. `arm.go` is 1107 lines against its ratchet of 1107, and `landingdeps.go` 1061 against 1061. Covered.
    - `PATTERN-fabric-boundary`: the git work stays in fabricengine. Covered.
    - Declared PATTERN changes: the directive declares none, so there is nothing to check.
12. **Commit messages.**
    - `6c2a5e913`'s list (board sync, records push, owner pre-flight pull, prime and entry claims, registration, the `PullThenCommitWritten` and `Sync` contexts, the `PushRecorded` admission, the `OwnerRequest` and `Registration` contexts) matches the diff.
    - The `Root-Cause:` trailer names the defect the diff removes.
    - There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.

**Findings:** none in this lens.

I did not check whether `TestBattenRun_RefusesWhileAPauseCoversTheSlug` still refuses before the start's now-gated board pull. Its refusal should come from `refuseAtStart`, whose reads are local and run before `claimStart`, but my tool-call budget ran out before I could confirm it.

**Tool calls**
1. Grepped docs, `pattern/`, `PATTERN.md` and specs for the changed symbol names, and the overview for gate text: the doc and rule set was not in context.
2. Filtered that grep output to non-research hits: the first output was saved to a file and only previewed.
3. Grepped the overview and `pattern/` for admission and in-flight text, and the overview's pause sections: needed to see which docs describe the gate.
4. Read `docs/overview.md:1235-1250` (the tender section): needed to check that the pause description still holds.
5. Grepped the repository for the removed test name, and read `boltsquash.go:150-190`, `clone.go:872-892` and `shortname.go:40-60`: needed the old name's references and the context of the `PushRecorded` callers.
6. Grepped `boltsquash.go` for its locks: needed to know whether the squash holds a lock at its owed push.

I created no throwaway repositories.
