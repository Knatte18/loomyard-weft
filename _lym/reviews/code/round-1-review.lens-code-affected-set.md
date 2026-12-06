```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I traced everything that calls, reads or asserts it, plus the rule documents that describe it, and checked whether the diff left any of it wrong.

**Per change: the set I found, covered or not**
- **`farmStartRetry` / `farmStartDue` removed, replaced by `farmcore.StartRetry` / `StartDue`.** Callers are `farmchoice.go` (`farmExpectBound`), `farmroute.go` (`awaitedDial` and its doc comment), `farmssh.go` (`startFarmInBackground` and its doc comment) and `farm_test.go` (`AStartARetryAgoIsNotAwaited`). A grep over `.go` and `.md` outside `_lym`/`.lym` finds no stale name left. Covered.
- **`farmBar` now calls `RunBar`.** The callers inside `gatecli` keep the same string contract. The `TestFarmBar` rows that remain still use it. The fallback integration rows still assert the printed "not the farm" lines. Covered.
- **`listenerDrainCause` now calls `ListenerDrain`.** Same signature and same cause text. `farmwire.Toolchain` has only Language and Version, so the struct comparison carries over to `farmcore.Toolchain` unchanged. Covered.
- **`runFarmListen` refusals now come from `ListenRefusal`.** The message texts are unchanged. Covered.
- **`run.go` listener start now calls `MayStartListener`.** Same condition. Covered.
- **New package `internal/farmcore`.**
  - `pattern/PATTERN-leaf-packages.md` and `docs/overview.md` both gain an entry. Covered.
  - Its sibling `internal/loomcore` appears in no other registry, so farmcore needs no further listing. Covered.
- **Tests renamed or merged** (`TestFarmStatusShows…`, `TestFarmRunSurvives…`, `TestListenerDrainCause`, `TestFarmStartDue`, `stayLocalWithoutAFarm`).
  - No Go or test reference is left.
  - The old names still appear in `docs/research/farm-build-store-timing.md` and `docs/research/speed/test-time-remeasure-2026-12-06/report.md`. Both are measurement reports, which are exempt. Covered.
- **File and doc comments.** The `farmrun_integration_linux_test.go` header, the `TestFarmListenerLifeCycle` doc, the `TestFarmFlowsOnOneLiveFarm` doc, the `getTheModulesItLacks` doc and the new `TestFarmListenAuthenticatesTheFarm` doc are all updated. One stays wrong: the `TestFarmFlowsOnOneLiveFarm` doc invariant (finding 2).
- **The diff acts on a study** (the Goal's Aim names `test-time-remeasure-2026-12-06`, section "Packages worth a fabricengine-style rewrite"). Its report preamble and its index entry in `docs/research/README.md` are not updated. Not covered (finding 1).
- **Commit trailers.** No `Pattern-Departure:` trailer is in the range, so none needs judging. Loosened-check trailers are outside this lens.

**Findings**

1. **BLOCKING, design.** Location: `docs/research/speed/test-time-remeasure-2026-12-06/report.md:3-12`, and `docs/research/README.md:452-453`.
   - The diff acts on this study's `internal/gatecli` row, yet leaves the report's `outcome` and the index entry's Outcome unchanged. PATTERN-research-preamble requires both to be updated in the same change.
   - Evidence: the rule, at `pattern/PATTERN-research-preamble.md` ("A change that acts on a study … updates the report's preamble and its index entry in the same change"). Earlier tasks that acted on this study each added their clause, e.g. `ts-fabriccli` and `ts-reed` in the report preamble at lines 9-19. The README index entry, which ends "no other ranked package has been acted on yet", still names no gatecli work. The docs diff piece `001-docs.diff` touches only `docs/overview.md`.
   - Fix: add a gatecli clause to the report's `outcome` and to its README index Outcome. The clause should say what was done and that the targets were missed.

2. **MEDIUM, design.** Location: `internal/gatecli/farmrun_integration_linux_test.go`, `showAWaitThatMovesToThisMachine` (`setGateKey(... gateslot.SlotsKey, "1")`), against the `TestFarmFlowsOnOneLiveFarm` doc.
   - The test's own doc states: "Every tier the flows run is declared before the listener starts: the listener can read a config file half rewritten as one with the farm off, and drain."
   - The status flow, now moved onto the shared farm, rewrites the default-layer gate config (`SlotsKey`) while the listener serves. That is the same layer file that holds `farm.enabled`. It can make the shared listener drain under the later flows (`RerunsLocallyAfterTheServerIsCut`, `EndsARunOfALostListener`).
   - The flow also leaks `gate.slots=1` into those later flows. On the base this flow had a hub of its own, so the rewrite could only affect itself.
   - Evidence: diff piece `004-internal-gatecli-part2.diff`, lines 118-119 (doc) and 317 (`setGateKey`). `farm_integration_linux_test.go:234` shows `FarmEnabledKey` written to the same `LayerDefault` file.
   - Fix: set `gate.slots` before the listener starts, in `TestFarmFlowsOnOneLiveFarm`'s setup. Alternatively, restore it in a cleanup and keep the write out of the served file. Either way, the doc invariant should hold.

Tool calls:
1. Grepped for registries listing the sibling `loomcore`, stale references to the removed or renamed tests, and the file headers of `farm_integration_linux_test.go`, `farmroute_test.go` and `farm_test.go`. My context had no search showing where a new leaf package must be registered or where the old test names live.
2. Read `pattern/PATTERN-research-preamble.md`, the preamble of the test-time-remeasure report and its README index entry. My context lacked the rule's text and the study's current preamble.

No throwaway repositories created.
