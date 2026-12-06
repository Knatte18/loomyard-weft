```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record. The record has no `Added after Discussion` entries.

**Decisions (Goal points) and the changes that build them**
- G1, `## Package`: tier1 at 20 s and tier2 at 30 s; farm decisions in a package that does no I/O, tested at tier0; one shared live farm. C1, C2, C4 and C5 build the structure. No change reaches the timing targets; see finding 1.
- G2, How 1: move the package's decisions into code that does no I/O, as tier0 rows. C1 and C2 build it for the farm decisions only. The rest of the package is not built; see finding 1.
- G3, How 2: few broad tests over one shared rig. C4 and C5 build it.
- G4, How 3: keep every behaviour the old tests pinned covered at the cheapest tier. C3 and C5 build it in part; see finding 3.
- G5, How 4: measure before and after, two runs each, in the change description. Built in part, in `_lym/landing/summary.md`; see finding 2.
- G6, Measurement calls: a grant of how to measure. Nothing in the diff has to build it.

**Changes and their trace**
- C1: new `internal/farmcore` (`doc.go`, `placement.go`, `listener.go`, tier0 tests, `testmain_test.go`). Traces to G1 and G2.
- C2: `gatecli` hands facts to `farmcore` and renders the result.
  - Files: `farm.go` (`runFarmListen`, `listenerDrainCause`), `farmroute.go` (`farmBar`, `awaitedDial` comment), `farmssh.go` (`farmStartDue`/`farmStartRetry` removed, `StartDue` call), `run.go` (`MayStartListener`), `farmchoice.go` (`farmExpectBound`).
  - Traces to G2.
- C3: `TestListenerDrainCause` and `TestFarmStartDue` removed and `TestFarmBar` rows trimmed (`farm_test.go`, `farmroute_test.go`). Forced by C1 and C2 (the rows moved to `farmcore`); also bears on G4.
- C4: the status, stalled-client, cut-server and lost-listener flows fold into `TestFarmFlowsOnOneLiveFarm`. Traces to G1 and G3.
- C5: live checks dropped. `stayLocalWithoutAFarm` and the listen refusals and token-restart step in `TestFarmListenAuthenticatesTheFarm` are gone. Traces to G3; also bears on G4.
- C6: support edits to the shared flows. These are the module cleanup in `getTheModulesItLacks`, records counted from `before`, `awaitIdleFarm`, `--no-carry` on the status call, tiers 8 and 9, two slots and `writeBlockingFixture`. Forced by C4.
- C7: `docs/overview.md` and `pattern/PATTERN-leaf-packages.md` list the new package. Forced by C1.
- C8: commits 866bc1091 (units part), 3a47b3115, d3bf67998 and fa1524166 change the heavy-tree units. Their net diff is zero, so there is nothing to trace.
- No change lacks a trace, so there is no unrequested-scope finding.

**Findings**

1. **BLOCKING, scope.** The diff misses the timing targets and leaves most of the package's decisions where they were.
   - Location: `internal/gatecli`; evidence in `_lym/landing/summary.md` lines 7, 54–58 and 72–73.
   - G1 sets 20 s at tier1 and 30 s at tier2. The change description's after figures are 75.6/76.1 s at tier1 and 67.0/71.4 s at tier2, against 55.3/69.3 s and 63.4/68.0 s before. That is no gain, and slower at tier1.
   - G2 asks for "the package's decisions" to move, and the Goal names all 196 tests and 76 builder calls. The diff moves only the farm decisions. Line 72 says the non-farm integration tests (`scopes_integration_test.go`, `test_integration_test.go`, `detachfront_integration_test.go`) were not rewritten, and line 73 says they hold most of the remaining time.
   - Fix: carry the same rewrite to the non-farm decisions and their tests until the targets are met. Otherwise the run's parent rules whether to accept a partial rewrite.

2. **MEDIUM, scope.** G5 asks for two runs per tier on the final commit, and only one usable run is given at tier1 and at tier2.
   - Location: `_lym/landing/summary.md` line 57–58 (the tier1 and tier2 rows of the figures table).
   - At tier1 and tier2, one of the two after runs is marked "failed". A failed run's time does not compare with a passing run's, so each tier has one usable after figure.
   - The tier2 rows also lack the summed test time that the tier1 rows give.
   - Fix: record two runs per tier on the final commit, or say plainly that each failed run's figure is not comparable.

3. **MEDIUM, scope.** Behaviour the old tests pinned is no longer covered at any tier, which G4 asks to keep.
   - Locations: `internal/gatecli/farmroute_test.go` (`TestFarmBar` rows removed), `farmrun_integration_linux_test.go` (`stayLocalWithoutAFarm` removed) and `farm_integration_linux_test.go` (`requireRefusal` calls removed). Evidence: diff piece 003, lines 536–563 and 144–174; piece 004, lines 42–102.
   - The `farmcore` rows pin only the rules. These are no longer checked anywhere:
     - **Fact collection in `farmBar`**, at `farmroute.go` in the `RunFacts` literal: `Checkout`, `Plain`, `HostLocal`, `MemoryCap`, `BuildOnly`, `FarmEnabled`, `ListenSet`, `InHub`, `Inherited`, `Copies`, and `VSTest` with `Invocations > 1`.
     - **Cause text rendered** for each of those bars.
     - **`run.go`'s listener-start condition**: that a call starts no listener with the farm off or no listen address.
     - **`runFarmListen`'s refusal messages** for outside a hub, farm off and unpaired.
   - The dropped `TestFarmBar` rows ran at tier0, so removing them saved no measurable time. Nothing in the range explains the removal, and no commit carries a `Loosened-Check:` trailer.
   - Fix: put back the dropped tier0 `TestFarmBar` rows as checks that `gatecli` collects each fact and renders each cause. Add one tier0 or broad check that reaches `runFarmListen`'s refusals and `run.go`'s listener start through `gatecli`.

Tool calls: none. I created no throwaway repositories.
