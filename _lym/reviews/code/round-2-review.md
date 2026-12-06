---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: design
    location: internal/reedcli/smoke_lifecycle_test.go#TestSmokeSessionReconcile
    summary: "reedcli tier2 still misses the board entry's 15 s target: one run on HEAD 62177a582 took 19.6 s at load 17.6, and the change description's after-figures (21.8 s, 21.1 s) predate the fix round, though the entry asks for two runs per tier on the final commit."
    fix: "The bar is the `internal/reedcli` tier2 package time of 15 s; it starts at 19.6 s, measured here with `lym gate test --wait --no-carry --host local --tier 2 ./internal/reedcli -- -count=1 -v` at load 17.6. The package time is set by its slowest parallel tests, so each of these must drop under 15 s: TestSmokeSessionReconcile (15.10 s, internal/reedcli/smoke_lifecycle_test.go), TestWatchdogReap (14.16 s, internal/reedcli/watchdogreap_integration_test.go), TestSmokeOrphanSession (14.18 s, internal/reedcli/smoke_staterecovery_test.go), TestSmokeColdStart (14.17 s, internal/reedcli/smoke_coldstart_test.go), TestSmokeSelvage (13.88 s, internal/reedcli/smoke_selvage_keepalive_test.go). Split each into independent parallel tests on their own hub copies, as TestSmokeLifecycle was split, or move its Go decisions to tier0 rows. Unverified: which steps of those tests carry their time, since this review read the per-test totals only, and whether the split alone reaches the bar under load. Then take two runs per tier on the final commit, the command above with --tier 0, 1 and 2 for both packages, and replace the After column of _lym/landing/summary.md's Measurements table with them, dropping the sentence that the figures predate the review round."
  - id: F2
    carries: F8
    severity: LOW
    class: design
    location: internal/reedengine/strandplan_test.go#TestLogColdAddAttribution_NamesTheSocketAndSessionOnlyWhenTheAddBooted
    summary: "Nothing pins that AddStrandUnless passes its pre-flight's booted value to logColdAddAttribution (strand.go:591), which the base's tier2 TestAddStrand_LogsAttributionOnlyOnColdBoot pinned; the fix only documents the gap, and its doc comment now says the same thing twice (It pins the helper alone. / It drives the helper alone.)."
    fix: "The fixer's reason, that the wiring needs a real cold boot, is met by internal/reedengine/ensuresession_integration_test.go, which already holds a serial tier2 cold boot: TestEnsureSession_BootedTrueOnColdSessionFalseOnWarm, built on newColdScratchEngine. At its end, build a second engine with newColdScratchEngine(t), call logs := logcapture.CaptureVerbose(t), call e2.AddStrand(AddSpec{Cmd: \"sleep 300\", Display: render.Display{Anchor: render.AnchorOwnWindow}}) and assert logs.String() contains \"reed: add self-healed a cold worktree's session\" and \"session=\"+e2.SessionName(); then logs.Reset(), add again, and assert the line is absent. Add the imports internal/reedengine/render and internal/testkit/logcapture, and add one line to that test's doc comment naming the cold-add attribution check. The test already runs serially, so no new serial test is added. In strandplan_test.go, delete the lines \"It pins the helper alone.\", \"It drives the helper alone.\" and \"No test pins that `AddStrandUnless` passes it the booted value of its session pre-flight.\" from the doc comment. Unverified: that t.Setenv of the scrub probe variable in that test leaves a second cold boot unaffected, and that the restored assertion fails once strand.go:591 passes false."
prior:
  - id: F1
    status: resolved
    answer: TestSharedWindowResizeHook_RealTmux now lives in sharedwindowresize_integration_test.go under //go:build !windows with no t.Skip.
  - id: F2
    status: resolved
    answer: TestOpenOwnWindowLocked runs every row on every OS and drops only @lym_unseen=1 from the expected options on Windows.
  - id: F3
    status: resolved
    answer: All five dropped tier2 assertion groups are back and each fails when its code breaks.
  - id: F4
    status: open
    answer: Carried as F1; reedcli tier2 measured 19.6 s on HEAD.
  - id: F5
    status: resolved
    answer: The teardown test is back to three cycles and a 2 s sibling stability window.
  - id: F6
    status: resolved
    answer: The pair engine is built before the backed-off wait; only Up runs inside the window.
  - id: F7
    status: resolved
    answer: The description gives 190 tier0 tests before and no longer names the Resume viewer assertion as dropped.
  - id: F8
    status: open
    answer: Carried as F2; a serial tier2 cold boot already exists to pin the wiring.
  - id: F9
    status: resolved
    answer: The expected set-hook argv uses literal hook text per row.
  - id: F10
    status: resolved
    answer: Four folds made; keeping the probe-sequence test is sound, since it pins calls through the engine's recorder that the pure-function test cannot see.
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
---

### [MEDIUM] reedcli tier2 still above the 15 s target, and no final-commit measurement

**Location:** internal/reedcli/smoke_lifecycle_test.go#TestSmokeSessionReconcile

**Issue:** The board entry sets 15 s per package and asks for two runs per tier on the final commit.
One tier2 run on HEAD 62177a582 took 19.6 s at load 17.6.
Five parallel tests each take 13.9–15.1 s, so the package cannot drop under 15 s while they stand.
The change description's after-figures predate the fix round, which it says itself.
The parent ruled this in scope, so it is carried as fixer work.

### [LOW] The cold-add attribution wiring is still pinned by no test

**Location:** internal/reedengine/strandplan_test.go#TestLogColdAddAttribution_NamesTheSocketAndSessionOnlyWhenTheAddBooted

**Issue:** At the base, `TestAddStrand_LogsAttributionOnlyOnColdBoot` drove a real cold `AddStrand` and pinned the attribution line.
The diff deletes it, and the tier0 replacement calls `logColdAddAttribution` directly, so `AddStrandUnless` could pass `false` at strand.go:591 and every test would still pass.
The board entry asks that every behaviour the old tests pinned stay covered.
The fixer's reason is that the wiring needs a real cold boot.
`ensuresession_integration_test.go` already runs one in a serial tier2 test, so the check costs no new serial test.
The fix also left two doc-comment lines that say the same thing.

## Focus verdicts

- ownwindow_integration_test.go and its split: no `t.Skip` for an OS reason remains in either file.
  The resize-hook test sits in `sharedwindowresize_integration_test.go` under `//go:build !windows`.
  `TestOwnWindow_RealTmux` keeps a `runtime.GOOS != "windows"` guard around one `@lym_unseen` assertion only, which matches production's `spawn.go:357`.
- `TestOpenOwnWindowLocked`: every row runs on Windows, and the only OS difference is dropping `@lym_unseen=1` from the expected options.
- Dropped tier2 assertions: each is restored, and each fails when its code breaks.
  - Parse-error boot and untargeted destroy-unattached are rows of `TestBoot_TmuxConf`.
  - Zoom keeping the shell button lit is in `TestBar_ThreeLinesExpandAsAClientRendersThem`.
  - Alt+Left `switch --prev` and the lit follow click (window unchanged, no recorder run) are in `TestBindings_KeysAndClicksThroughARealClient`.
    The lit follow check waits a fixed 250 ms before its negative check, which matches the base's `settle()`.
  - The Resume viewer check in `TestOwnWindow_RealTmux` computes its expected window from the listing by an independent rule: the highest index among own-window strands.
  - The Selvage pane after a cold add is in `TestCommand_ColdHub`.
- Limits: the teardown cycle count (3) and sibling window (2 s) equal the base.
  The boot-signal window went from 3.1 s at the base (100 ms × 31) to 2.25 s (150 ms × 15).
  That makes the check stricter, so it is no loosened check, and F6's fix keeps engine construction out of it.
  `TestWatchdogDaemon` passed in the run above.
- `AddStrandUnless`: no test pins the cold-boot value reaching `logColdAddAttribution`; carried as F2.
- Tautology: the expected values in `ownwindow_test.go` and `windoworderplan_test.go` are literals or engine inputs such as `e.geom.PaneCwd`.
  None calls the production function it checks, now that the hook text is literal.

## Rejected

- `TestRelevantWindow` carries `TestNewAgentWindowSelected`'s doc comment, and `TestNewAgentWindowSelected` has none.
  This is so at the base too, so it is not this diff's defect.
