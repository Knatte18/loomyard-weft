---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/shuttleengine/startupsetup.go#setupScreenError
    summary: A setup-screen start still classes as the transient TransientAgentStart in shedtransient.Class, so the shed driver relaunches a step onto the same first-run screen within its bound, against the diff's own claim that such a start is never launched again.
    fix: "In internal/shuttleengine, add an exported sentinel `ErrSetupScreen` (next to ErrNotStarted) and give setupScreenError an `Is(target error) bool` method that reports `target == ErrSetupScreen`, keeping Unwrap returning ErrNotStarted so errors.Is(err, ErrNotStarted) still holds. In internal/shedtransient/shedtransient.go#Class, before the `errors.Is(err, shuttleengine.ErrNotStarted)` case, return \"\" when errors.Is(err, shuttleengine.ErrSetupScreen), so the failure is no driver-bounded transient and its way forward reaches the operator. Add a row to the existing table test of shedtransient.Class asserting the empty class for a setup-screen error. Unverified: whether burlerengine/fix.go:333, burlerengine/review.go:280 and landingshed/fixerrun.go:337 also relaunch on ErrNotStarted; read each and exclude ErrSetupScreen there too if it does."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountenv.go#markOnboardingDone
    summary: An empty or malformed .claude.json in an area config directory makes every launch on that account fail, the operator's own `lym claude login` included, with a decode error that names no way forward, and no test pins that such a file is left unwritten.
    fix: "In markOnboardingDone, when the ReadJSON error matches state.ErrDecode, return an error that keeps the path and ends with `; way forward: repair or remove <path>, which Claude Code rebuilds, then run the step again` (format the real path in). Add a row to TestMarkOnboardingDone in accountenv_test.go with existing `{not json` that expects a non-nil error holding `way forward:` and the file's bytes unchanged; the test table then needs a wantErr field beside untouched."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountverbs.go:119
    summary: ResolveAccount's auto refusal still hard-codes `lym claude login <letter>`, so inside an area it omits the area-shell step every other login refusal now names.
    fix: "Replace the literal `` `lym claude login <letter>` `` in the ResolveAccount refusal at accountverbs.go:119 with a %s filled by c.loginStep(\"<letter>\"), as noLoginRefusal in accountrow.go does."
  - id: F4
    severity: LOW
    class: design
    origin: handler
    location: internal/shuttleengine/claudeengine/startup.go#setupScreenShown
    summary: StartupSetup ends a start at once with no retry, yet it rests on a heading needle alone below the last box rule, with no layout evidence such as a caret or option line below the heading; a capture with no input box drawn (a resumed transcript mid-render, or a dialog that replaces the box) whose visible text quotes a heading kills the start outright.
    fix: "In setupScreenShown, require besides the heading a line below it that carries gateCaretMarker, as both first-run pickers draw (pane-first-run-theme.txt line 24, and the login picker row in TestStartup_Classification). Add a TestStartup_Classification row whose capture is the heading in prose with no box and no caret below it, expecting StartupReady or StartupPending as the remaining classifiers answer."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/windowsize.go#shellOptionArgvs
    summary: tmux runs default-command through `default-shell -c`, and default-shell stays the bare shell, so under zsh the wrapping `zsh -c` still sources ~/.zshenv and under fish `fish -c` still reads config.fish; the no-startup-file claim in the code doc and docs/area-contract.md holds only for bash.
    fix: "Unverified: how tmux runs default-command was taken from tmux's documented behaviour, not from a run. In shellOptionArgvs, when noStartupFiles is set and the shell has a noStartupFileFlags entry, pin default-shell to /bin/sh so the wrapper reads no startup file, keeping default-command as `<shellPath> <flag>`; then confirm with one tmux-tier test in internal/reedengine, run by name. If that change is not wanted, narrow docs/area-contract.md and the reedengine doc.go and windowsize.go comments to say that zsh still reads ~/.zshenv and fish its config through the wrapper."
  - id: F6
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountenv.go#markOnboardingDone
    summary: The seed creates a missing area account config directory through state.UpdateJSON's mkdirParents at mode 0o755, while RegisterAccount creates account directories at 0o700, and that directory later holds .credentials.json.
    fix: "In markOnboardingDone, call os.MkdirAll(dir, 0o700) before state.UpdateJSON, returning its error wrapped with the directory's path."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/accountenv_test.go#TestSetupWayForward
    summary: The row InsideAnAreaItNamesTheLoginVerbInAShellOfTheArea re-pins the area loginStep text that TestPrepare_ExportsTheResolvedAccount's area refusal row already pins; only the account taken from account.json and the placeholder are new to SetupWayForward.
    fix: "Drop the InsideAnAreaItNamesTheLoginVerbInAShellOfTheArea row, and with it the inArea field of the test table."
---

### [MEDIUM] A setup-screen start is still a driver-bounded transient in the shed

**Location:** `internal/shuttleengine/startupsetup.go#setupScreenError`, read by `internal/shedtransient/shedtransient.go:41`.

**Issue:** `setupScreenError` unwraps to `ErrNotStarted`, and `shedtransient.Class` maps every `ErrNotStarted` to `TransientAgentStart`.
`TransientAgentStart` is `DriverBounded` (`internal/shedengine/transient.go:45`), and `sheddriver/driverules.go:388` settles it as `ClassAgentFailure`.
A shed step that meets Claude's first-run or login screen is thus relaunched within the driver's bound onto the same screen,
which `shuttleengine/doc.go` and `engine.go`'s `StartupSetup` comment rule out ("never launched again").
`startRetryable` closes the shuttle-level retry only.

### [LOW] A malformed `.claude.json` blocks the account with no way forward

**Location:** `internal/shuttleengine/claudeengine/accountenv.go#markOnboardingDone`.

**Issue:** `state.ReadJSON` wraps `ErrDecode` for an empty or malformed file (`internal/state/state.go:139-143`), and `accountLaunch` returns it.
`OperatorLaunch` reaches the same `accountLaunch`, so `lym claude login`, the recovery step itself, fails the same way.
No data is lost, since `UpdateJSON` also aborts on a decode error, but nothing pins that guard and the error offers no step.
Rated LOW rather than MEDIUM: Claude Code rarely leaves the file malformed, and the error names the file's path.

### [LOW] `ResolveAccount`'s refusal skips the area login step

**Location:** `internal/shuttleengine/claudeengine/accountverbs.go:119`.

**Issue:** The diff routes every login refusal's step through `loginStep`, except this one, which still names the bare verb.
Inside an area, it now judges logins in the area folder, yet never sends the operator to a shell of the area.

### [LOW] The setup classification is fatal on a needle alone

**Location:** `internal/shuttleengine/claudeengine/startup.go#setupScreenShown`.

**Issue:** `Startup`'s own doc says a needle alone does not make a gate, since a transcript can quote it, and it asks for positive layout evidence.
`StartupSetup` is graver than a gate: `checkLivenessTick` ends the start at once and `startRetryable` refuses a relaunch.
Yet it rests on the heading alone below the last `─` rule.
Any capture with no input box drawn, such as a dialog that replaces the box, counts its whole visible text.
So does a frame before the box renders.
In either, a quoted heading ends the start.
The test row "ready agent prose quoting a first-run heading" covers only the case with a box below the prose.

### [LOW] zsh and fish wrappers still read a startup file

**Location:** `internal/reedengine/windowsize.go#shellOptionArgvs`.

**Issue:** `default-shell` is still `shellPath`, and tmux runs `default-command` through it with `-c`.
`bash -c` reads no startup file, so bash, the case the board entry saw, is fixed.
`zsh -c` sources `~/.zshenv`, and `fish -c` reads `config.fish`, before either execs the flagged inner shell.
`docs/area-contract.md` states that zsh and fish start with no startup file.
The tmux behaviour is taken from its documentation, not from a run.

### [NIT] The seeded config directory is created world-readable

**Location:** `internal/shuttleengine/claudeengine/accountenv.go#markOnboardingDone`.

**Issue:** `mkdirParents` (`internal/state/state.go:66`) uses 0o755, against `RegisterAccount`'s 0o700 for an account directory (`accountregistry.go:206`).
Claude Code writes `.credentials.json` at 0600, so only the listing is exposed.

### [NIT] `TestSetupWayForward` re-pins the area step text

**Location:** `internal/shuttleengine/claudeengine/accountenv_test.go#TestSetupWayForward`.

**Issue:** The area text of `loginStep` is already pinned by the `TestPrepare_ExportsTheResolvedAccount` refusal row at `accountenv_test.go:177`.
The rows that read the account from `account.json` and fall back to the placeholder are new to `SetupWayForward`.

## Rejected

- code-correctness finding 1 at MEDIUM: kept as F2 at LOW. The file is Claude Code's own and rarely malformed, no data is lost, and the error names the path. It is merged with code-tests' LOW on the missing malformed-file row.
- code-tests NIT on the row `OutsideAnAreaItNamesTheLoginVerbForTheRunsAccount`: `accountrow_test.go` reaches the bare login text through a refusal, not through `SetupWayForward`'s record read. The row also pins that the run's own account number is named, which the board entry asks for.
- code-correctness note on a bordered `╭─╮` setup screen being missed: no recorded Claude first-run screen draws such a border, so this is no defect.
- The focus question on scope (the usage token read and transcript reader changes): these are not beyond scope. Inside an area the home folder is not granted, so those readers had to move with the login check, as code-scope traced.
- Merge danger `two-way`, `shuttle`: the seed sets one key in Claude Code's own file and leaves its format alone, so a revert undoes everything else. `shuttle` names the package tree that holds every behavioural change but the area pane-shell flag, and F5 covers that flag.
- Both `Root-Cause:` trailers name the defect the diff removes, not a symptom. One is the area login check stat'ing the home directory. The other is the theme picker's caret read as ready with no state for an operator-only screen.
