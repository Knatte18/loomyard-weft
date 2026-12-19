# Card 14 — batten-tier0-rig-wiring

**Create:**
- `internal/battencli/rig_test.go`
- `plan:internal/battencli#TestBattenCLI_ActsOnEachMovedRule` -> `func TestBattenCLI_ActsOnEachMovedRule(t *testing.T)`

**Move:**
- `internal/battencli#newFakeReceiver`
- `internal/battencli#countingHold`
- `internal/battencli#holdNothing`
- `internal/battencli#runCommand`
- `internal/battencli#writeStatus`
- `internal/battencli#newPreDriveReceiver`
- `internal/battencli#writeBattenSeed`
- `internal/battencli#requireNoStatus`
- `internal/battencli#wiredPrime`
- `internal/battencli#intentionallyNil`

**Delete:**
- `internal/battencli#TestBattenRun_RefusesWhileAPauseCoversTheSlug`
- `internal/battencli#TestPreDriveCheck`
- `internal/battencli#TestBattenPreRun_ContinuePass`
- `internal/battencli#TestBattenPreRun_ResumeParked`
- `internal/battencli#TestBattenPreStep_RefusalKinds`
- `internal/battencli#TestBattenPreRun_ReopensTheWindowWithNoClientAttached`

**Uses:**
- `internal/battencli#TestBattenDriverDeps`
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/battencli#battenCLI`

**After:**
- `13-batten-arm-rules`

**Intent:**
Give `internal/battencli` a `tier0` rig and one wiring test, and delete the wired `tier0` tests whose rules card 13 moved (D2, D3, D6).

`internal/battencli/rig_test.go` is a new support-only file, `untagged`, in `package battencli`.
It holds the receiver fake and its helpers, moved unchanged: `newFakeReceiver`, `countingHold`, `holdNothing`, `runCommand` and `writeStatus` from `run_test.go`, `newPreDriveReceiver`, `writeBattenSeed` and `requireNoStatus` from `predrive_test.go`,
and `wiredPrime` and `intentionallyNil` from `wire_seams_test.go`, the fixture of `TestWire_EverySeamFilled`.
Their callers keep compiling unchanged, being in the same package: the kept tests of `run_test.go`, `wire_seams_test.go` and `driverdeps_test.go`,
and those of `predrive_test.go` (`TestFreshStartCommitsWorktreeCreateThroughTheSeam`, `TestFreshStartSeedCommitFailure` and `TestBuildShed_TellsTheMachine`).
The D7 guards keep their assertions: `TestBattenDriverDeps` builds on `newFakeReceiver` and `TestWire_EverySeamFilled` on `wiredPrime`, both now in the rig; `TestNoBareGoStatement` uses no fixture.

`TestBattenCLI_ActsOnEachMovedRule`, `tier0`, drives `battenPreRun` and `battenPreStep` over `newFakeReceiver` with one case per refusal or action card 13 left in a method, asserting that `battenCLI` calls the function and acts on its answer:

- a pause covering the slug refuses `run` with the covered exit code, a pause entry for another slug seeds as today, and a hub-wide pause refuses;
- a hand-over refuses naming `lym adopt <beam>`, a landed run whose status file stands refuses naming `lym batten cleanup --apply` and a different slug, and an act-rule wait refuses naming `lym batten run <slug>`;
- a held cancel lock refuses the pre-drive seeding, and a cancelled record refuses naming `lym batten cancel` and `--remove`;
- a continue pass of a run its dobby does not drive refuses with `PassExitContinueRefused`, and a resume of a parked run its dobby does not drive refuses;
- a held run lock gives `KindBusy`;
- a status past Open-Window with no client attached runs the window command once, a pass that reopens nothing runs the reconcile and opens no window, and a teardown whose task worktree is gone opens no window.

Each refusing case asserts the refusal's message and way forward (`PATTERN-refusal-way-forward`); no case asserts a kind or reason a row of `TestArmRules` holds.
It adds about 0.5 s to one `tier0` run.

The deleted tests and where each goes:

- `TestBattenRun_RefusesWhileAPauseCoversTheSlug` (`pausehold_test.go`): its kind cases are rows of `TestArmRules`' `actRefusalKindOf` subtest, and its scope and text cases are the pause and hand-over cases above.
- `TestPreDriveCheck` (`predrive_test.go`): its four subtests are `preDriveStopOf` rows, and its wiring is the cancel-lock case.
- `TestBattenPreRun_ContinuePass` and `TestBattenPreRun_ResumeParked` (`continue_pass_test.go`): their rows are `continuePassReason` and `dobbyRunReason` rows, and their wiring the continue-pass and resume-parked cases.
- `TestBattenPreStep_RefusalKinds` (`step_test.go`): its six rows are `preStepKindOf` rows, and their texts the done-slug, cancelled-record, act-rule-wait and run-lock cases.
- `TestBattenPreRun_ReopensTheWindowWithNoClientAttached` (`reopen_window_test.go`): its rule rows are `windowReopens` rows, and its reconcile rows the window cases above.

No file is emptied: each keeps its other tests for the package's cut card to judge.

**ImpactSummary:** test-only; six wired tests go with their rows in `TestArmRules` and their wiring and texts in one new test, and ten helpers move file with no change to their callers.
