```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal points of the decision record and each Goal point to the changes that build it.

**Decisions.** The record has only a Goal, no Decisions and no `Added after Discussion` entries.
- **G1:** a hub names the sandbox hubs it owns in its config.
- **G2a:** that hub's run sessions may write a sandbox hub's hub-wide config.
- **G2b:** they may write its `_tenter/` policy.
- **G2c:** they may write its board, which the Seen paragraph states as the refusal of creating tasks on another hub.
- **G3:** those writes stay refused on every other hub.

**Per change:**
- **C1** traces to G1. It is in `internal/creelconfig` (`config.go`, `template.yaml`, `doc.go`, `config_test.go`): the `SandboxHubsKey` constant, the `SandboxHubs` field classed as guard, the template entry, the doc and a test row. The rewording of the `ConfigSpec` doc is forced by C1, since the new key grants authority.
- **C2** traces to G2a, G2c and G3. It is the new `internal/sandboxhub` package: `Permits`, `RunMayWrite`, `recordedSandboxes` and their tests. It is the shared decision both guards call.
- **C3** traces to G2a and G3. It is in `internal/configcli`: `hubWriteRefusal` takes `sandboxWrite`, `realHubWriteGuard` passes `sandboxhub.RunMayWrite`, the guard paragraph of `doc.go` changes, and a refusal row and a permit row are added to `TestDispatchLayers`. That one guard covers the set, preset, menu and `reconcile --layer default` paths.
- **C4** is forced by C3. It is commit e26eb565c, which builds a fuller prime fixture in `configcli_test.go`. The new permitted row is the first `prime` row whose guard reaches `fabricengine.IsPrimeWorktree` and so lists the worktrees.
- **C5** traces to G2c and G3. It is in `internal/boardengine` and `internal/boardcli`: `Config.SandboxOwnerRun`, the `Board.sandboxOwnerRun` field, `checkTaskCreation` and `refuseTaskCreation`, `sessionOf` in `boardcli`, the doc lines in both packages and the new rows of `TestTaskCreationGuard`.
- **C6** is forced by C2, C3 and C5. It is the creel paragraph of `docs/overview.md`, which describes the new behaviour.
- No change traces to nothing, and no `Pattern-Departure:` trailer is present or needed.

**Per decision:**
- G1 is built by C1.
- G2a is built by C2 and C3, with C4 forced.
- G2b is built by no change.
- G2c is built by C2 and C5.
- G3 is built by C2, through `Permits`'s own-hub and unlisted-hub cases, and by the refusal rows in C3 and C5.

**Findings**

1. **MEDIUM, class `scope`.** Location: Goal point G2b (`_tenter/` policy), which no hunk of the diff touches.
   - The Goal names `_tenter/` policy beside config and board as what the owning hub's runs should change on their sandbox hubs, and the diff changes nothing for it.
   - The change description's design decision "`_tenter/` policy needs no lym change" (`_lym/landing/summary.md`) holds as far as lym goes. A grep for `_tenter` and `TenterConfigDirName` finds no lym writer of the directory and no guard that refuses writing it. Its only uses are read paths: `internal/tenting/tenting.go:332`, `internal/lymdirs/dirs.go:24`, and the doc and way-forward texts in `internal/shuttleengine/doc.go:51` and `internal/gatecli/redfirstcheckout.go:250`.
   - A changed `_tenter/` policy still takes effect only after the operator approves it from a host shell (`confinement.ApproveLine` in `redfirstcheckout.go:250`).
   - A tented run of the owning hub reaches a sandbox hub's Bolt checkout, and the machine record of hubs that `recordedSandboxes` reads, only through grants the operator adds to the owning hub's policy. The summary says as much.
   - So G2b, and in tented runs G2a and G2c too, rests on operator-side grants and approvals the diff neither makes nor documents anywhere a reader of the repository would find them.
   - Whether that meets the Goal is the parent's call. Either record it as accepted, or add a doc line, for example in the `creel.sandbox_hubs` paragraph of `internal/creelconfig/doc.go` or in `docs/overview.md`, saying the owning hub's tent must grant the sandbox hubs and the machine record of hubs.

No other scope finding:
- The board refusals the diff leaves in place apply to a run session on every hub, its own included, so lifting them is not part of "on another hub". They are `UpsertTaskWithRecord`'s refusal to replace a stored record (`internal/boardengine/recordupsert.go:30`), `checkParkChanges` (`park.go:58`), `MoveInQueue` (`queue.go:130`) and the serve and open refusal (`serveopen.go:47`).
- The hub-wide config commit goes through `newHubCommit` (`configcli.go:924`), not a `lym fabric` verb, so `fabriccli/roleguard.go` does not stand in the way of G2a.

Tool calls:
1. A grep of `internal` and `cmd` for `_tenter`, `TenterConfigDirName` and "own hub" guards. My context had no search for writers or guards of `_tenter/`.
2. A read of `internal/fabriccli/roleguard.go` lines 1–80 and `configcli`'s `resolveReal`. I needed to know whether the fabric role guard sits on the config commit path, which my context did not show.

I created no throwaway repositories.
