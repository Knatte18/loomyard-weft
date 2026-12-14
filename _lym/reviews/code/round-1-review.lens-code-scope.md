```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points in the decision record. The record has no `Added after Discussion` entries.

**Per change**
- **C1, compiling importers.** Covers `changereach.go` `importersOf`, `packagesOutside`, `packageDirs` and `changedModules`; the `scope.go` `importers` field and its use on the ownOnly and changedOnly paths; the importer vet run in `tiers.go` `planTierRuns`; `TestImportersOf_*`; the new `TestPlanTierRuns` row; the `scopes_integration_test.go` `wantArgs` change; and the "Importers" section of `stepsdoc.go`. Traces to G1 ("compile the test packages of the changed packages' importers").
- **C2, `--guards` beside targets.** Covers `targetsReach` and its call in `computeScope`, `recordingTests` and `importsRecordingKit`, the `sc.recordings` merge in `scanGuards`, `TestRecordingTests`, `TestScanGuards_RunsTheRecordingTestsBesideTheGuardTests`, the second paragraph of the "Importers" section of `stepsdoc.go`, and the `docs/overview.md` sentence. Traces to G2. The vet of impacted packages outside the targets traces to the Goal's "Widen targeted gates to what the change can break".
- **C3, card unrun-test report.** Covers `cardtiers.go` `scopePackages`, `unrunEditedTestLines`, `tierTestsCall`, `testFunctionTiers` and `parsedTestTiers`; the `run.go` card branch; `TestUnrunEditedTestLines`; and the unrun-tests paragraph in `stepsdoc.go`. Traces to G3, which allows a report in place of a run.
- **C4, farm skip matching.** Covers `counters.go` `missingCapabilitySkip`, the `TestCounters` rows, `farmdoc.go` and `docs/gate-farm.md`. Traces to G5.
  - The approval-store alternative matches the Goal's second case.
  - The `skipped inside a farm run` alternative is not one of the Goal's two named cases. It traces to G5's general sentence ("report or fail on tests skipped for a missing host capability"). I raise no finding for it.
- **C5, doc and file moves.** Covers the `doc.go` sections moved into `stepsdoc.go`, the "Held tests section" rewording in `doc.go`, and `cardDependents`, `cardChanges` and `parentMergeBase` moved from `scope.go` into `changereach.go`. These are forced by C1–C3:
  - At the base, `doc.go` was 996 lines and `scope.go` 998, so the additions would pass the PATTERN-file-length cap.
  - Neither file is on the ratchet.
- **C6, test helper.** The `vet ` skip added to `test_integration_test.go` `summaryLogPathOf` and its comments. Forced by C1, whose vet run prints a summary line of tier0.
- **C7, live flow test.** The notice prefix in `TestGateTest_LiveFlowsOverOneHub`. Forced by C2, which prints a no-parent notice. It carries a `Loosened-Check:` trailer.

**Per decision**
- **G1, compile the importers' test packages:** built by C1.
- **G2, `--guards` with a target runs the guards the branch diff touches, tmux recordings among them:** built by C2, only in part. The selection takes only test files that import a recording kit themselves. That gap belongs to the correctness lens, so it is noted here and not raised.
- **G3, card gate runs or reports tier2 tests:** built by C3, as a report.
- **G4, a run agent's tmux-tier call that names no package is refused:** this already holds at the base (`run.go` `tmuxTierRefusal`), so no change is needed.
- **G5, farm gate reports or fails on capability skips:** built by C4 for the approval-store case only. The Landlock host-git case is not built; see the finding below.

**Findings**

1. Severity BLOCKING. Class `scope`. Location: `internal/gatecli/counters.go:96` (`missingCapabilitySkip`).
   - **Summary:** the Goal's first farm case is not built. The host git tests skip on a farm host with "tenter does not enforce here: &lt;layers&gt;". Tenter names its layers in lower case, `namespaces` and `landlock`. The regex matches only `\bLandlock\b` (case-sensitive), `user bus`, `approval store` and `skipped inside a farm run`, so those skips still pass the farm gate.
   - The change description says "The Landlock case therefore already held on the current tree". The diff does not bear that out, and no measurement backs it.
   - **Evidence:**
     - `internal/fabricengine/broadhostgit_linux_test.go:193` and `internal/tenting/agentpolicy_hub_linux_test.go:102` call `t.Skipf("tenter does not enforce here: %s", check.NotEnforced)`.
     - `internal/tenting/tenting.go:720` defines `const layerLandlock = "landlock"`.
     - `LayerNames` at `internal/tenting/tenting.go:850` names the layers as tenter lists them, for example `namespaces (...)`.
     - The only capitalised Landlock skip is `internal/creelcli/smoke_broker_test.go:256`, which is not a host git test.
   - **Fix:** make the farm gate count a "tenter does not enforce here" skip as a missing host capability, either through a regex alternative or by matching case-insensitively. Add a `TestCounters` row carrying that wording, and correct the summary's Landlock claim.

No throwaway repository was created.

Tool calls:
1. Read `tenting.go` `layerLandlock` and `LayerNames`, and the `broadhostgit` skip. My context did not hold how tenter names the Landlock layer, or the host git tests' skip wording.
2. Searched the test files for Landlock, not-enforced and namespaces skip messages. My context lacked the full set of capability skips, which I needed to check G5's first case.
