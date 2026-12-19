# Card 14 — batten-tier0-rig-wiring

**Create:**
- `internal/battencli/rig_test.go`
- `internal/battencli/wiring_test.go`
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
- `internal/battencli#writeBoardHub`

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
- `11-batten-beam-catchup-rules`
- `12-batten-dobby-read-rules`
- `13-batten-arm-rules`

**Intent:**
Give `internal/battencli` a `tier0` rig and one wiring test, and delete the wired `tier0` tests whose rules card 13 moved (D2, D3, D6).
The wiring test also takes the wiring of the rules cards 11 and 12 move out of wired `tier0` tests.

`internal/battencli/rig_test.go` is a new support-only file, `untagged`, in `package battencli`.
It holds the receiver fake and its helpers, moved unchanged: `newFakeReceiver`, `countingHold`, `holdNothing`, `runCommand` and `writeStatus` from `run_test.go`, `newPreDriveReceiver`, `writeBattenSeed` and `requireNoStatus` from `predrive_test.go`,
and `wiredPrime` and `intentionallyNil` from `wire_seams_test.go`, the fixture of `TestWire_EverySeamFilled`,
and `writeBoardHub` from `startguard_test.go`, which the wiring test's `HubSlots` case builds its hub with.
Every caller of the moved helpers is in package `battencli` and keeps compiling unchanged.
The D7 guards keep their assertions: `TestBattenDriverDeps` builds on `newFakeReceiver` and `TestWire_EverySeamFilled` on `wiredPrime`, both now in the rig; `TestNoBareGoStatement` uses no fixture.

`TestBattenCLI_ActsOnEachMovedRule`, `tier0`, in the new `internal/battencli/wiring_test.go`, drives the hooks `battenPreRun` and `battenPreStep` over `newFakeReceiver`, and for one card-12 case `HubSlots` over a hub on disk,
with one case per refusal or action the rule cards left in a method, asserting that the caller calls the function and acts on its answer:

- a pause covering the slug refuses `run` with the covered exit code, a pause entry for another slug seeds as today, and a hub-wide pause refuses;
- a hand-over refuses naming `lym adopt <beam>`, a landed run whose status file stands refuses naming `lym batten cleanup --apply` and a different slug, and an act-rule wait refuses naming `lym batten run <slug>`;
- a parked verdict refuses with its parked way forward, a failed `runVerdict` read refuses naming the re-run, and an act verdict goes on to seed the status;
- a seeded run with no cancel marker seeds a running Worktree-Create status and clears the row-notice marker, running no reconcile and no window command;
- a held cancel lock refuses both hooks, `battenPreStep` with `KindBusy`, writing no status and leaving the row-notice marker;
- a missing seed refuses `battenPreStep` with `KindBusy` and `battenPreRun`, each ending in the fresh-start way forward, with no status written;
- a held cancel marker refuses the built shed's `Step` with no producer called and the status unchanged;
- a cancelled record refuses naming `lym batten cancel` and `--remove`;
- a step over a done status refuses naming `lym batten cleanup --apply`, the task branch to delete locally and on the remote, and a different slug;
- a step over a status that does not decode gives `KindUnseeded`;
- a step whose reconcile answers owned elsewhere refuses naming the owner and `lym adopt <beam>`;
- a continue pass of a run its dobby drives passes and posts one detach notice, even with a `runVerdict` seam that answers a covering pause, one of a run its dobby does not drive refuses with `PassExitContinueRefused`,
  and neither runs the reconcile, the catch-up, the window command or the pusher start;
- a resume of a parked run its dobby drives passes, and one its dobby does not drive refuses `battenPreRun` and `battenPreStep` with the same text and runs no catch-up;
- a held run lock gives `KindBusy`;
- a status past Open-Window with no client attached runs the window command once, a `--no-reopen` pass runs the reconcile and opens no window, a status at Land whose history holds an Open-Window entry opens no window with no client attached and `batten.close_window` on, and a teardown whose task worktree is gone opens no window.

The rules cards 11 and 12 move get one case each:

- a catch-up that answers `ErrOriginUnreachable`, a `boardengine.RegistrationError` or another error refuses `battenPreRun` with that refusal's message and way forward, exiting `PassExitOriginWait` for the unreachable origin, over `newFakeReceiver`'s catch-up seam as `TestRunCmd_ResumeDispositions` does;
- `HubSlots` over one hub on disk, built with `writeBoardHub`, holding a run that holds a slot and one that holds none, both parented on the prime, is read twice:
  as the dobby of another beam the run that holds a slot counts (`OtherRuns` 1), and as the prime's own dobby it is left out (`OtherRuns` 0).

Each refusing case asserts the refusal's message and way forward (`PATTERN-refusal-way-forward`); beyond the `KindBusy` named above, which shows the method acts on the answer, no case asserts a kind or reason a row of `TestArmRules` holds.
It adds about 0.5 s to one `tier0` run.

The deleted tests and where each goes:

- `TestBattenRun_RefusesWhileAPauseCoversTheSlug` (`pausehold_test.go`): its kind cases are rows of `TestArmRules`' `actRefusalKindOf` subtest, and its scope, text and go-on cases are the pause, hand-over, landed-run, cancelled-record, parked-verdict, failed-read and act-verdict cases above.
- `TestPreDriveCheck` (`predrive_test.go`), subtest by subtest:
  `SeededRunWithNoMarkerSeedsTheStatusAndClearsTheRunMarkers` is the seeded-run case,
  `CancelMarkerRefusesBothHooksWritingAndClearingNothing` the held-cancel-lock case,
  `MissingSeedRefusesBothHooksNamingTheFreshStart` the missing-seed case,
  and `BuiltShedRefusesUnderTheRunLockCallingNoProducerAndLeavingTheStatus` the built-shed case;
  the stop each refusal rests on is a `preDriveStopOf` row.
- `TestBattenPreRun_ContinuePass` and `TestBattenPreRun_ResumeParked` (`continue_pass_test.go`): their rows are `continuePassReason` and `dobbyRunReason` rows, and their wiring the continue-pass and resume-parked cases.
- `TestBattenPreStep_RefusalKinds` (`step_test.go`): its six rows are `preStepKindOf` rows, and their wiring and texts the done-status, cancelled-record, act-rule-wait, run-lock, decode-failure and reconcile-owned-elsewhere cases.
- `TestBattenPreRun_ReopensTheWindowWithNoClientAttached` (`reopen_window_test.go`): its rule rows are `windowReopens`, `closesWindowAt` and `pastOpenWindow` rows, and its reconcile rows the window cases above.

No file is emptied: each keeps its other tests for the package's cut card to judge.
A `grep -rn` for each deleted test name over `pattern/` and the package's `.go` files finds any citation, which is pointed at the row or case that now holds the rule.

**ImpactSummary:** test-only; six wired tests go with their rows in `TestArmRules` and their wiring and texts in one new test, and the helpers move file with no change to their callers.
