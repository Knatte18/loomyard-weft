# Card 13 — batten-arm-rules

**Create:**
- `plan:internal/battencli#actAnswer` -> `type actAnswer struct`
- `plan:internal/battencli#actRefusalKind` -> `type actRefusalKind int`
- `plan:internal/battencli#actRefusalKindOf` -> `func actRefusalKindOf(a actAnswer, statusFound bool) actRefusalKind`
- `plan:internal/battencli#preDriveStop` -> `type preDriveStop int`
- `plan:internal/battencli#preDriveStopOf` -> `func preDriveStopOf(cancelHeld, seedFound bool) preDriveStop`
- `plan:internal/battencli#continuePassFacts` -> `type continuePassFacts struct`
- `plan:internal/battencli#continuePassReason` -> `func continuePassReason(f continuePassFacts) string`
- `plan:internal/battencli#dobbyRunFacts` -> `type dobbyRunFacts struct`
- `plan:internal/battencli#dobbyRunReason` -> `func dobbyRunReason(f dobbyRunFacts) string`
- `plan:internal/battencli#preStepStage` -> `type preStepStage int`
- `plan:internal/battencli#preStepKindOf` -> `func preStepKindOf(stage preStepStage) string`
- `plan:internal/battencli#windowReopens` -> `func windowReopens(switchOn, statusFound, past, attachChecked, attached, closed bool) bool`
- `plan:internal/battencli#TestArmRules` -> `func TestArmRules(t *testing.T)`

**Edit:**
- `internal/battencli#battenCLI.refuseByAct`
- `internal/battencli#battenCLI.preDriveCheck`
- `internal/battencli#battenCLI.refuseContinuePass`
- `internal/battencli#dobbyRunOf`
- `internal/battencli#battenCLI.battenPreStepUnmarked`
- `internal/battencli#battenCLI.reopenWindow`

**Intent:**
Split the rules of the pause hold, the pre-drive check, the continue pass, the resume of a parked run, the pre-step refusal kinds and the window reopen from their seam reads into pure functions (D1), in a new production file `internal/battencli/armrules.go`.
`arm.go` is on the ratchet of `cmd/lym/filelength_test.go` and may only shrink: each method keeps its reads and its effects and loses its rule to the new file, so `arm.go` gets shorter.

- `actRefusalKindOf` is the switch of `battenCLI.refuseByAct`: no refusal, owned elsewhere on a hand-over, covered by a pause, done slug for a landed terminal run whose status file exists, or the plain refusal.
  `actAnswer` holds whether the verdict refuses, hands over, is a pause cover and is landed and terminal, which the method maps from the `runfsm` verdict, so no row builds a verdict.
  A `runVerdict` read error keeps its rerun refusal in the method, ahead of the rule.
- `preDriveStopOf` is the rule of `battenCLI.preDriveCheck`: a held cancel lock stops, then an absent seed stops; the method keeps the cancel lock read, the seed read and the refusal texts.
- `continuePassReason` is the rule of `battenCLI.refuseContinuePass`: no status file, a status not running at Run-Shed, a gone or unreadable task worktree, a run the parent's dobby does not drive, or a full pass owed, each giving its reason, or "" to admit.
  `continuePassFacts` holds those answers, the read errors mapped to booleans.
- `dobbyRunReason` is the reason `dobbyRunOf` gives, which the resume-parked refusal and `UndrivenReason` read: an unresolved parent worktree, an unresolved geometry, an unreadable state, or a run the state does not name.
- `preStepKindOf` maps where `battenCLI.battenPreStepUnmarked` stopped to its `shedverbs` kind: the held run lock and a refused pre-drive seeding are `KindBusy`, a status decode failure and a failed seed are `KindUnseeded`, and every other stop is `KindBootstrap`.
  The method names the stage it stopped at and returns `preStepKindOf(stage)` with its error.
- `windowReopens` is the rule of `battenCLI.reopenWindow`: the `open_window` switch is on, a status is found and is past Open-Window, the client check answered and no client is attached, and the window is not closed for good, which `windowClosed` reads from the `close_window` setting.
  The method maps a `clientAttached` seam error to `attachChecked` false, so no row holds an error, and keeps the reconcile it runs, which card 14's wiring test asserts.

The kind functions answer only a kind: each refusal's text, way forward included, stays in its method, so card 14's wiring test asserts each one.
Pause-scope matching, which picks whether a pause entry covers the slug, stays in the method ahead of `actRefusalKindOf` (`arm.go:944-947`), and card 14's wiring test reaches it.

Behaviour does not change: each rule keeps its inputs and answers, as in `836cd4121`.

`TestArmRules`, `tier0`, is one table test with one subtest per function.
Its rows carry the kind and reason cases of `TestBattenRun_RefusesWhileAPauseCoversTheSlug`, `TestPreDriveCheck`, `TestBattenPreRun_ContinuePass`, `TestBattenPreRun_ResumeParked`, `TestBattenPreStep_RefusalKinds` and `TestBattenPreRun_ReopensTheWindowWithNoClientAttached`;
the window rows include the switch off, a client check that failed, a fresh start with no status, and a past Close-Window with `close_window` off.
It adds about 0.1 s to one `tier0` run.

**ImpactSummary:** six members of `internal/battencli` call new pure rules; no signature change, `UndrivenReason`'s callers outside the package see the same reasons, and `arm.go` shrinks.
