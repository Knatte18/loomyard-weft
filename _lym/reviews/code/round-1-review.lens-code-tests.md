```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Each critical behaviour and the test that would catch its break**

1. **The login check judges the area folder, not the home folder, inside an area.** This was the root cause. `TestPrepare_ExportsTheResolvedAccount` pins it with the row `InsideAnAreaALetterWhoseAreaDirectoryHoldsNoLoginIsRefusedNamingTheLoginStepInTheArea` (accountenv_test.go:177). The home folder holds a login and the area folder holds none, so the launch is refused. Covered.
2. **Seeding onboarding keeps every other key of `.claude.json`.** A break here loses data. `TestMarkOnboardingDone`'s rows `AFileWithOtherKeysKeepsThem` and `AFileThatSetsTheKeyFalseGetsItSetTrue` pin it. Covered.
3. **Seeding leaves a malformed or empty `.claude.json` unwritten.** A break here also loses data. Nothing in the diff pins it. `markOnboardingDone` relies on `state.ReadJSON` and `state.UpdateJSON` aborting on a decode error. No test.
4. **An area launch writes the seed.** `TestPrepare_ExportsTheResolvedAccount` asserts `hasCompletedOnboarding: true` in the area folder (accountenv_test.go:206–213). Covered.
5. **A setup screen ends the start at once, is never relaunched, and still matches `ErrNotStarted`.** The `TestStartup_DiedStartLaunchesAgain` row "a start on the provider's setup screen ends at once and is not launched again" pins it: with `retries: 1` it expects one launch, `errors.Is(err, ErrNotStarted)`, no sleep, and the error text names the screen and the step. Covered.
6. **The theme picker's caret is never read as ready.** `TestStartup_Classification` pins it with the row "first-run theme picker is a setup screen", which uses the recorded fixture `pane-first-run-theme.txt`. Covered.
7. **Prose above the input box that quotes the heading still reads as ready.** The `TestStartup_Classification` row "ready agent prose quoting a first-run heading" pins it. Covered.
8. **The completion-signal tripwire counts the new died return.** `completionsignal_enforcement_test.go` was updated from 3 to 4. Covered.
9. **An area pane's shell gets its no-startup-file flag, and a session outside an area is unchanged.** `TestPinGeometryOptionsLocked/AnAreaSessionStartsItsShellWithNoStartupFile` pins it. This is not critical, but it is covered.
10. **The usage token read and the transcript reader take the area folder.** Neither is critical and neither has a test. That is no finding.

**Findings**

- **LOW · design** — `internal/shuttleengine/claudeengine/accountenv_test.go:222` (`TestMarkOnboardingDone`)
  - **Summary:** no row pins that a malformed or empty `.claude.json` is left byte for byte and the call returns an error. That is the guard against losing data in the operator's Claude state file.
  - **Evidence:** accountenv.go:320–323 returns on the `ReadJSON` decode error, and state.go:153 says `UpdateJSON` aborts on a decode failure. The table's rows (accountenv_test.go:235–240) are all valid JSON.
  - **Fix:** add a row, for example `existing: "{not json"`, that expects an error and the bytes unchanged.
- **NIT · consistency** — `internal/shuttleengine/claudeengine/accountenv_test.go:383–391` (`TestSetupWayForward`)
  - **Summary:** two rows re-pin text that other tests already pin.
    - The row `InsideAnAreaItNamesTheLoginVerbInAShellOfTheArea` checks the `loginStep` text in an area, which the `TestPrepare_ExportsTheResolvedAccount` row at accountenv_test.go:177 already pins.
    - The row `OutsideAnAreaItNamesTheLoginVerbForTheRunsAccount` checks the bare `lym claude login` form, which accountrow_test.go:193 already reaches.
  - **Evidence:** only `SetupWayForward` reading `account.json` is new: the account it names, and the placeholder when there is no record.
  - **Fix:** drop the in-area row, or keep the test to the account-from-record and placeholder rows.

**Tool calls**

1. Searched the claudeengine tests for `lym claude login` and the shuttleengine tests for `StartupSetup`/`SetupWayForward`. My context held only the diff's test hunks, not the existing tests that might already pin these texts.
2. Read `internal/shuttleengine/startup_test.go` lines 500–575. The diff showed only the new row and the added assertions, not whether the test asserts `ErrNotStarted` and the launch count.

I created no throwaway repositories.
