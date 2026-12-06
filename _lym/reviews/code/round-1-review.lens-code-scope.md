```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to the board entry's goal points and flagged any change or goal point left unmatched.

**Goal points.** The record holds no `Added after Discussion` entries, so these come only from the board entry under `## Goal`:
- G1 (Package): the tier2 tests of `internal/reedengine` and `internal/reedcli` reach the 15 s target each, the four named slow real-tmux tests are cut, one tmux test is kept per behaviour only tmux can show, and the window decisions are tested without tmux.
- G2 (Aim): a fabricengine-style rewrite that makes the tests fast.
- G3 (How 1): the decisions are tested as tier0 table rows over code that does no I/O.
- G4 (How 2): a few broad tests over one shared rig.
- G5 (How 3): every behaviour the old tests pinned stays covered, at the cheapest tier.
- G6 (How 4): two before and two after measurements, given in the change description.
- G7 (Measurement calls): the measurement runs are granted, so nothing is built for this point.

**Per change, the goal point it traces to:**
- C1. New tier0 files (`ownwindowplan_test.go`, `windoworderplan_test.go`, `attachplan_test.go`, `bindingsplan_oplock_test.go`, `lifecycleplan_test.go`, `strandplan_test.go`) and the grown tier0 files (`ownwindow_test.go`, `windoworder_test.go`, `follow_test.go`, `tmuxconf_test.go`, `window_test.go`, `spawn_test.go`, `probe_test.go`, `bootwindowlog_test.go`, reedcli `watchdog_test.go`). Traces to G3 and G5.
- C2. Tier2 merges, deletions and parallelising across both packages, including the bindings rig 4→1, bar 3→1, the `TestBoot_TmuxConf` server cut, the `TestSmokeLifecycle` and `TestSmokeStateRecovery` splits, `runUnlessNameSteps` and the unreadable-state step folded into `TestCommand_ColdHub`, and the `TestWatchdogReap` and `TestWatchdogDaemon` merges. Traces to G1, G2 and G4.
- C3. `reedCLI.watchdogSinkDir` seam (`internal/reedcli/cli.go:97-99`, `internal/reedcli/watchdog.go:831-835`). It lets `TestWatchdogDaemon` run in parallel (G1/G4), so it is forced by C2.
- C4. `logColdAddAttribution` pulled out of `AddStrandUnless` (`internal/reedengine/strand.go:538-591`). It lets the attribution line be pinned at tier0 (G3), so it is forced by C1.
- C5. `TestSmokeSwitchDeclinesStencilSeedPass` moved from tier2 to tier1 (`smoke_switchseed_test.go:625`). Traces to G5 (cheapest tier) and G1.
- C6. Shorter waits and timings in tests: the `waitForProbe` poll, `doubleClickGap`, `assertSiblingStaysLive`, the `compressedReapTiming` cycle, `watchdogSignalTestBase` and the teardown cycles 3→2. Traces to G1 and G2.
- C7. Research docs: `docs/research/README.md` index entry and the `test-time-remeasure-2026-12-06/report.md` preamble. Forced by C1 and C2 acting on the study, under PATTERN-research-preamble.
- C8. Change description, Measurements table. Traces to G6.

No change traces to nothing, so there is no unrequested scope.

**Per goal point, the changes that build it:**
- G1: C2, C3, C5, C6. Only partly built (finding 1).
- G2: C2, C6.
- G3: C1, C4.
- G4: C2.
- G5: C1, C5. Only partly built (finding 2).
- G6: C8.
- G7: nothing to build.

**Findings:**
1. **MEDIUM · scope · `internal/reedcli` (tier2 suite).** The goal's 15 s target is not met for reedcli tier2, and no record entry or parent correction excuses it. Evidence: decision-record `## Goal` → `## Package` asks for "target 15 s each". `_lym/landing/summary.md` lines 3–4 and 62 give reedcli tier2 at 21.8 s and 21.1 s after, and say only "brings them toward the 15 s target".
2. **MEDIUM · scope · `internal/reedengine/ownwindow_integration_test.go` (Resume step).** The goal says to keep every behaviour the old tests pinned covered, but the diff drops the assertion that the viewer ends on the newest relaunched own window after Resume. No tier holds an end-to-end counterpart, and the change description admits the drop without naming it a parent correction. Evidence: `_lym/landing/summary.md:70-72`; the removed block in diff piece 014, lines 13–38; decision-record `## How`, third bullet.

No tool calls made. No throwaway repositories created.
