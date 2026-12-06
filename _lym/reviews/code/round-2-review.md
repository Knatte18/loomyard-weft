---
verdict: APPROVED
prior:
  - id: F1
    status: open
    answer: "Class now returns the empty class for ErrSetupScreen, and burler and landingshed no longer relaunch, but two start paths still reach the shed driver as a transient. gatefixer marks its start failure TransientAgentStart, and webster wraps it in ErrFixerFork, and Class matches both before its ErrSetupScreen case. multillm's writerExit rebuilds a writer seat's start failure from its text with plain ErrNotStarted. Carried as F1."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: "The fixed-differently route is the review's own alternative; the code docs, docs/area-contract.md and docs/overview.md now say that only bash's wrapper reads no startup file, bar BASH_ENV, and that zsh and fish wrappers still read one."
  - id: F6
    status: resolved
  - id: F7
    status: resolved
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/shedtransient/shedtransient.go#Class
    summary: "A setup-screen start is still a driver-bounded transient on two paths, so the shed driver relaunches the step onto the same first-run screen. (1) gatefixer.SpawnOrAttach (internal/gatefixer/spawn.go:129) marks a failed Start TransientAgentStart, and webster wraps a fixer spawn failure in ErrFixerFork; Class returns TransientFixerFork and then any existing mark before it reaches its ErrSetupScreen case. (2) MultiLLMProducer.writerExit (internal/shedadapters/multillm.go:309) rebuilds a writer seat's start failure as plain ErrNotStarted plus the seat's StartError text, because seatengine keeps only err.Error() of a failed seat start (internal/seatengine/engine.go:321), so Class returns TransientAgentStart."
    fix: "In internal/shedtransient/shedtransient.go#Class, move the ErrSetupScreen test to the top, right after the nil check and before the ErrFixerFork and TransientOf checks: `if errors.Is(err, shuttleengine.ErrSetupScreen) { return \"\" }`, and drop the now-redundant case from the switch; update the doc comment to say a setup-screen start is matched first. This covers gatefixer, since transientError and fixerForkError both unwrap to the cause. Add rows to the TestClassAndMark table in shedtransient_test.go for `shedengine.MarkTransient(shedengine.TransientAgentStart, errors.Join(shuttleengine.ErrNotStarted, shuttleengine.ErrSetupScreen))` and for the same error wrapped in a websterengine ErrFixerFork error, both expecting the empty class. For the writer seat: in internal/seatengine/engine.go add a `setupScreen bool` field to seatRun, set it at the failed-start site (line 321) to `errors.Is(err, shuttleengine.ErrSetupScreen)`, add an exported `SetupScreen bool` field to SeatResult that seatRun.result copies, and in internal/shedadapters/multillm.go#writerExit replace `shuttleengine.ErrNotStarted` in the `seat.StartError != \"\"` case with `shuttleengine.Result{SetupScreen: seat.SetupScreen}.NotStartedCause()`. Unverified: whether webster's fixerForkError construction site passes the gatefixer error through with %w; its Unwrap returns the wrapped error, which was read, but the call site that builds it was not."
---

### [MEDIUM] A setup-screen start still relaunches through the gate fixer and a writer seat

**Location:** internal/shedtransient/shedtransient.go#Class

**Issue:** The round-1 fix makes `Class` return the empty class for `ErrSetupScreen`, and excludes it in `burlerengine` and `landingshed`.
`Class` checks `websterengine.ErrFixerFork` and then `shedengine.TransientOf` before its new case, though.
`gatefixer.SpawnOrAttach` marks every failed `Start` as `TransientAgentStart` at `internal/gatefixer/spawn.go:129`, so a cold fixer that opens on Claude's theme picker or login screen is classed `agent-start`.
`sheddriver/driverules.go:388` maps that class to `ClassAgentFailure`, and the driver re-runs the step onto the same screen.
Separately, `MultiLLMProducer.writerExit` at `internal/shedadapters/multillm.go:309` wraps plain `shuttleengine.ErrNotStarted`.
`seatengine` keeps only `err.Error()` of a failed seat start (`internal/seatengine/engine.go:321`), so the setup-screen cause is lost and `Class` answers `TransientAgentStart`.
The round's `mapOutcome` change covers only the chair, not a writer seat that ends the step.
Both paths contradict `shuttleengine/doc.go`'s claim that such a start is never launched again.

## Focus verdicts

Each focus entry was reached and judged; no directive was departed from.

- Setup-screen classing and relaunching callers: `shedtransient.Class`, `burlerengine/fix.go`, `burlerengine/review.go`, `landingshed/fixerrun.go`, `aheadalign.go`, `fixreview.go`, `shedadapters/bouncer.go` and the chair path of `multillm.go` no longer relaunch. The gate fixer and the writer-seat path still do; see F1.
- `setupScreenShown` now needs a caret on a line below the heading, beside the below-last-box-rule check. The added row pins that a quoted heading with no box and no caret is pending. The dashed `╌` preview rules in the theme fixture are no box rules, since `isBoxRule` requires `─`, so the fixture's heading counts.
- `shellOptionArgvs`: the narrowed claim holds. A `bash -c` wrapper reads only `BASH_ENV`, a `zsh -c` wrapper reads `~/.zshenv`, and `fish -c` reads `config.fish`, as the docs now say.
- `markOnboardingDone`: a missing directory reads as a missing file, since `ReadJSON` tolerates an absent lock directory. It is created at 0o700 before `UpdateJSON`. An empty or malformed file wraps `state.ErrDecode` and is refused with a repair-or-remove way forward, and nothing is written. The rewritten file is created through `os.CreateTemp`, so it keeps mode 0600.
