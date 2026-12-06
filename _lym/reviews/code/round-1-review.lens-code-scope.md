```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points.

**Decisions** (the board entry's `## Goal`; the record holds no `Added after Discussion` entries):
- G1: An area's first boot reaches a working session, or stops with the operator's exact step. This covers the seeded onboarding, the named login step or a verb for it, and never granting write on the host's `~/.claude*`.
- G2: The startup error names the onboarding or login screen and its way forward, in place of "the provider never became ready".
- G3: Either grant read on `~/.bashrc` or start the pane shell without it; choose one and document it.
- G4: Document an area hub's first boot in the area docs.

**Per change:**
- C1: The pane shell starts with no startup file in an area (`reedengine/windowsize.go` `noStartupFileFlags` and `shellOptionArgvs`, `pinGeometryOptionsLocked`, `doc.go`, `windowsize_test.go`). Traces to G3. The `attach_test.go` and `serverconfig_integration_test.go` call-site edits are forced by the signature change.
- C2: A new state, `StartupSetup` (`engine.go`). It is classified by Claude's `setupScreenShown` (`startup.go`, fixture `pane-first-run-theme.txt`, `startup_test.go` rows). The tick ends the start at once (`wait.go` `checkLivenessTick`), `startRetryable` refuses a relaunch (`run.go`), and the error comes from `setupScreenError` and `notStartedError` (`startupsetup.go`). Traces to G2. The `fakes_test.go` guide, the `startup_test.go` row, `shuttleengine/doc.go` and the completion-signal tripwire count 3→4 (`completionsignal_enforcement_test.go`, commit `c09390ef2`) are forced.
- C3: `SetupWayForward` and the `SetupScreenGuide` interface (`accountenv.go`, `engine.go`, `TestSetupWayForward`). Traces to G2 (the way forward) and G1 (names the login step for the run's account).
- C4: `accountConfigDir` (`accountenv.go`) now resolves to the area directory inside an area, and `registeredAccounts` (`accountregistry.go`) uses it. Traces to G1: the login check is judged where the session reads, so `lym beam start` refuses before launch and names the step.
  - The usage token read (`selfreading.go:137`), the transcript reader (`transcriptread.go:129`) and the listing (`accountregistry.go:279`) change through that one function. They are a forced consequence, not separate scope: inside an area the home folder is not granted, so those readers could not read the host directories either.
- C5: `loginStep`, used by `checkLogin`, `noLoginRefusal` and `unboundAccount` (`accountrow.go`, `accountenv.go`); `checkLogin` becomes a method, so the `OperatorLaunch` call site changes too. Traces to G1, naming the command, where it runs and for which account. The `TestPrepare` refusal row is forced.
- C6: `markOnboardingDone`, called from `accountLaunch` (`accountenv.go`, `TestMarkOnboardingDone`, the `TestPrepare` seed assertion). Traces to G1, seeding onboarding in the area directory. It writes only under the area's directory, so no write lands on the host's `~/.claude*`.
- C7: `docs/area-contract.md` (the "First boot" section and the no-startup-file lines), `docs/overview.md`, and the `claudeengine/doc.go` paragraphs. Traces to G4, and to the "document" half of G3.
- C8: Comment rewording and merging in `wait.go` (the `abandonStartup` doc and the `checkLivenessTick` trailing comment) and `run.go` (the `lastStartupCapture` doc). This is forced by the file-length ratchet: the summary states both files sit at their ratchet entries and the edits are line-neutral. The wording keeps the same meaning, so it is not unrequested scope.

**Per decision:**
- G1: C3, C4, C5, C6.
- G2: C2, C3.
- G3: C1, C7.
- G4: C7.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built.

Tool calls: none; the inherited context held everything this lens needed. No throwaway repository was created.
