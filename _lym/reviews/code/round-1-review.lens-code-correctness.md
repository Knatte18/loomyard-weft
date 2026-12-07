```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff changes against a concrete case.

**Cases run**

- **`treeBound.hold`, nested ask.** Subtest `P/S` asks while `P` is in `holders`. The prefix walk finds `P` and returns before it draws a ticket, so the ticket sequence stays contiguous. Correct.
- **`hold`, first ask on an empty bound** (12 free, ask 4). It draws ticket 0, which equals `servedTicket` 0, and 12 ≥ 4, so there is no wait. `free` becomes 8, `servedTicket` 1, and it broadcasts. Correct.
- **`hold`, head of line short of units** (free 3, ticket 5 asks 4, ticket 6 asks 1). Ticket 6 blocks behind 5 by design. A holder's Cleanup adds its units and broadcasts. Ticket 5 then passes, advances `servedTicket` and broadcasts, which wakes ticket 6. There is no lost wakeup: every change to `free` or `servedTicket` is followed by a Broadcast under `mu`. Correct.
- **`hold`, ask larger than the bound.** The largest weight is `farmTreeUnits` = 4, below `heavyTreeUnits` = 12, so no ask waits forever. Correct.
- **`hold`, wait log at the 1 s boundary.** `waited` is measured after the wait ends and logged when it is ≥ `heavyTreeWaitShown`. `t.Logf` runs under `b.mu`, which is harmless. Correct.
- **`hold`, failing test.** A test that fails after taking units frees them through `t.Cleanup`, which deletes the holder, adds the units back and broadcasts. A test cannot fail while it is blocked in `Wait`. Correct.
- **Parallel-slot deadlock.** A holder whose subtests call `t.Parallel` could starve when every `-parallel` slot is held by a test waiting for units. Every rig that now holds for its whole flow runs its subtests in sequence: `scopesHub.step`, `detachRig.step`, `TestGateRunner`'s subtests at lines 1810 and 1839, both farm flow tests, and `TestGateTest_LiveFlowsOverOneHub`. None calls `t.Parallel` below its top level. No deadlock.
- **Deadline before an ask.** Each new or moved hold comes before any context, cap or lease starts: `newScopesHub`, `newScenarioHub`, `newDetachRig`, `TestGateRunner` (whose `startRunner` builds its lease later, inside a subtest), `newFarmRig`, `newStartScriptRig`, `TestFarmPair`, `TestFarmListenAuthenticatesTheFarm` and `TestGateTest_DetachedRun_OutsideAHub`. A later `startGate` or `scopes:874` ask inside one of these flows is skipped as nested, so no step's ticket wait can spend a deadline. Correct.
- **`TestFarmLeaseFlowsOnOneLiveFarm` without tiers 4–7.** Its fallback and attempt rows build an in-process `tierRun` with number 6 (`farmroute:371`, `farmattempt:132` and `:452`) and never read tier6 from the hub config. The listener does not look a tier up by its lease name. `cancelAStalledClientAndCarryAPass` runs tier0 over `./pkg`, which stays the passing fixture because no worktree flow rewrites it first. `rerunLocallyAfterTheServerIsCut` uses tier8, and `showAWaitThatMovesToThisMachine` uses tier9; both stay declared. Correct.
- **`TestFarmWorktreeFlowsOnOneLiveFarm` without the lease setup.** It runs without `SlotsKey` 1 and without farm `SlotsFlag` 2. `matchLocalAndSeeTheWorktree` and `getTheModulesItLacks` run one call at a time with `awaitIdleFarm` or an idle-status wait before each farm call, so neither needs two farm slots or a single local slot. Their order and the module flow's cleanup are as before. Correct.
- **Two farms side by side.** Each rig gets its own short hub, socket path (`farmPaths(h.Location)`), free port and test root. The shared toolchain and cache directories were already shared by servers running at once before this change, for example the listener life-cycle test beside the old flow test. Correct.
- **`lightTreeUnits` holders that call `lymbin.BuildFarm`.** These are `TestFarmListenAuthenticatesTheFarm`, `TestFarmPair` and `newStartScriptRig`. `BuildFarm` compiles `./cmd/lymfarm` with `go build` once per test binary, and has no prebuilt path. If one of these tests is the first caller, the Go compiler runs in its tree under one unit. Not correct: see finding 1.

**Findings**

1. **LOW, design.** Location: `internal/gatecli/heavytree_test.go:17-18`, with the light holds at `farm_integration_linux_test.go:227`, `pair_integration_linux_test.go:95` and `:508`.
   - Summary: a test weighted as a light tree "whose processes build nothing" can be the first caller of `lymbin.BuildFarm`, which runs `go build ./cmd/lymfarm` in its tree. That compile then runs under 1 unit instead of the 2 or 4 a building tree takes.
   - Evidence: `internal/testkit/lymbin/lymbin.go:255-285` (`BuildFarm` runs `compileFarm` once, with no prebuilt path). The three light tests each call `lymbin.BuildFarm(t)` right after their hold, at `farm_integration_linux_test.go:229`, `pair_integration_linux_test.go:96-97` and `:515`.

No other wrong result, swallowed error or inconsistent state turned up on the changed paths.

Throwaway repositories created: none.

Tool calls:
1. The scopes and scenario `step` helpers, `TestGateRunner`'s subtests and the farm tier arguments: the manifest did not show whether those subtests run in parallel, which decides the slot-deadlock case.
2. `t.Parallel` sites in the scopes, budget and detach files and the scenario flow: same reason, for the remaining rig users.
3. A search of `farmlisten`, `farmserve` and `gatecli` for a tier lookup by name: to settle whether the lease test still needs tier6 declared once tiers 4–7 left it.
