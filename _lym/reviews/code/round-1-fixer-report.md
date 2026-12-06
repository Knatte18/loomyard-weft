---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Did not pin default-shell to /bin/sh, which the review proposed: /bin/sh does not exist under psmux on Windows, the pin changes the shell every other tmux command of the session runs through, and the tmux behaviour is unverified. Took the review's own alternative instead and narrowed the claim in windowsize.go, reedengine/doc.go, docs/area-contract.md and docs/overview.md to bash, naming that zsh and fish wrappers still read a startup file and that bash reads one through BASH_ENV."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer-report, round 1

## What changed

- **F1** (`7761f059f`, `6fb6107d7`):
  - `shuttleengine.ErrSetupScreen` is new, and `setupScreenError.Is` matches it beside the `ErrNotStarted` it unwraps to.
  - `shedtransient.Class` returns the empty class for it, with a `TestClassAndMark` row.
  - The burler `fix.go` and `review.go` not-started cases skip it, so its error reaches the caller unflattened.
  - Follow-up from the self-check: `RunGated` flattens a not-started start to `Result.NotStarted` and text, which lost the sentinel.
    `Result.SetupScreen` is set there, and `Result.NotStartedCause` rebuilds the error for the shed sites that rewrap it (`bouncer.go` `judgeDiedError`, `multillm.go` chair).
  - `landingshed` `startFailure` keeps returning the cause, now matching `ErrSetupScreen` for a flattened chair result, so the attempt record is still rolled back.
    `markStartFailure` leaves that cause unmarked at the three call sites.
  - Tests: `TestStartup_DiedStartLaunchesAgain` asserts `errors.Is(err, ErrSetupScreen)` on its setup row, `TestStartup_RunGatedMappings` has a setup-screen row asserting `SetupScreen`, and `TestFixerRun_Outcomes` has a row for an unmarked setup-screen start with the record kept.
  - Red-checked, each run through `lym gate test` and failing with the code broken:
    - `TestClassAndMark/not_started_on_the_setup_screen_is_no_transient`, with the `ErrSetupScreen` case removed: `Class = "agent-start", want ""`.
    - `TestStartup_DiedStartLaunchesAgain/a_start_on_the_provider's_setup_screen…`, with `Is` returning false: failed on the `ErrSetupScreen` assertion.
    - `TestStartup_RunGatedMappings/a_start_on_the_setup_screen…`, with the `SetupScreen` assignment removed: `SetupScreen = false; want true`.
    - `TestFixerRun_Outcomes/a_start_that_ended_on_the_setup_screen…`, with `markStartFailure` always marking: `run() error = … never became ready`, a marked error.
  - Not red-checked: the burler `fix.go` and `review.go` guards, which have no test.
- **F2** (`954fe3343`): `markOnboardingDone` returns a `state.ErrDecode` refusal ending `; way forward: repair or remove <path>, which Claude Code rebuilds, then run the step again`.
  `TestMarkOnboardingDone` has a `{not json` row asserting the way forward and the file's bytes unchanged.
  Red-checked with the branch disabled: the row failed.
  The doc comment (`a3782f32d`) names the refusal.
- **F3** (`6a8a7dfd5`, `741b8180e`): `ResolveAccount`'s auto refusal names `c.loginStep("<letter>")`.
  A fork found the same literal in the unregistered-number refusal in `accountrow.go`, and it now names `c.loginStep(choice.letter)` too.
  No test row was added: the existing rows still pass and the area wording is pinned by the `TestPrepare_ExportsTheResolvedAccount` area refusal row.
- **F4** (`f65d93939`): `setupScreenShown` needs a line carrying `gateCaretMarker` below the heading.
  `TestStartup_Classification` has a row of a quoted heading with no box and no caret, expecting pending.
  Red-checked with the caret check removed: the row failed.
- **F5** (`db4fbb695`, `df1f78d50`): docs and comments narrowed, as the disposition says.
  The self-check's `BASH_ENV` finding is folded in: bash's wrapper reads no startup file unless `BASH_ENV` names one.
  No tmux-tier test ran, since no pin was made.
- **F6** (`954fe3343`): `markOnboardingDone` calls `os.MkdirAll(dir, 0o700)` before `state.UpdateJSON`.
  Not tested: a NIT, not a coverage gap.
- **F7** (`954fe3343`): dropped the `InsideAnAreaItNamesTheLoginVerbInAShellOfTheArea` row, the `inArea` field and its engine setup from `TestSetupWayForward`.

## Self-check

Every lens returned a report.

- fix-consistency, MEDIUM: setup-screen starts still flatten to `Result.NotStarted` on `RunGated` paths. Fixed, see F1.
- fix-affected-set, MEDIUM: the same flattened paths. Merged with the line above and fixed.
- fix-proposal, MEDIUM: the same flattened paths. Merged with the line above and fixed.
- fix-code-correctness, LOW: a setup-screen start no longer rolled back the fixer attempt record. Fixed: `startFailure` keeps returning the cause and `markStartFailure` does the skipping.
- fix-consistency, LOW: `markOnboardingDone` doc omits the refusal and the permission. Fixed.
- fix-consistency, LOW: `doc.go` and `engine.go` do not name `ErrSetupScreen`. Fixed.
- fix-affected-set, LOW: `accountrow.go` unregistered-number refusal bypasses `loginStep`. Fixed, see F3.
- fix-proposal, LOW: no test covers the burler and shed start-guards. Partly fixed: `TestFixerRun_Outcomes` covers `markStartFailure`, and the burler guards have no test; see Deferred.
- fix-proposal, LOW: F5 docs ignore `BASH_ENV`. Fixed, see F5.

## Disputed

None.

## Deferred

None of the seven findings is deferred. Two parts of the F1 chain are left undone:

- The burler `fix.go` and `review.go` guards have no test. Both need a seat-run fake that returns a setup-screen error, which `burlerengine` has no fixture for. Adding one is a test-seam task for the run's parent to size.
- `seatengine` flattens a seat that never started to `SeatResult.StartError` text (`internal/seatengine/engine.go:321`), and `multillm.go`'s writer seat rewraps it as a bare `ErrNotStarted`. A setup-screen writer seat is therefore still a transient there.
  Closing it takes a setup-screen field on `seatengine.SeatResult`, a change beyond this round's findings; the run's parent decides whether it belongs here.

## Rulings

None reached this round.
