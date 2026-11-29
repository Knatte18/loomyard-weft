```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, name the test row that would fail if it broke.

## Per-behaviour list

- **`Session.PreLaunch`, the checks over a given session** (`internal/kwinplace/prelaunch.go:50`): pinned by `TestPreLaunch` (`internal/kwinplace/prelaunch_test.go:14`). It now calls the method on a hand-built `Session`.
- **`ThisSession` returns the process's own env and `exec.LookPath`** (`prelaunch.go:43`): no row. It is two lines of wiring with no logic, so this is not a finding.
- **`Session.OpenWindow`, placing decided by the session's checks** (`prelaunch.go:74`):
  - The placing-true path is pinned by `TestStart_HandsEachPlacedWindowToThePlacementChild/EachPlacedWindowReachesTheChild`. Its hand-off only happens when the recorded session passes.
  - The not-placed path (pid 0, logged reason) is not changed by the diff, so there is no new obligation.
- **`termwindow.Konsole(program)`, and `resolve` using it** (`termwindow.go:96`): pinned by the `TestResolve` rows `KonsoleOnX11` and `KonsoleOnWayland` (`termwindow_test.go:35-36,62`). `IsKonsole` fails if `Konsole` drops `separate`. The integration hand-off test also opens through it.
- **`kdekit.Names` and `kdekit.Embedded` read the embedded recordings**: pinned by `TestRecordings_PassThePlacementChecks` (`recordings_test.go:17-29`), which checks for no names and for decode errors.
- **`kdekit.Session` answers from a recording, positive path**: pinned by the same test's `PreLaunch(true)` assertion (`recordings_test.go:33`).
- **`kdekit.Session`, a variable the recording lacks reads as unset and a program it lacks is not on PATH**: no row (finding T2).
- **The recording names its source: command, date, machine and the Plasma and KWin versions**: only command, date and machine are asserted (finding T3).
- **`kdekit.Opener` opens through the real opener over the recorded session**: pinned by the integration row `EachPlacedWindowReachesTheChild`. It needs placing true and a pid above 0 from `true`.
- **Start hands each placed window to the child with its title and prime flag**: pinned by the integration row's `withoutPIDs` versus `want` comparison (`start_integration_test.go:140-154`).
- **Start hands each placed window with that window's own pid**: no strict row (finding T1).
- **A failed hand-off warns once per window, the worktree stays started and no places entry is written**: pinned by row `AFailedHandOffWarnsAndTheWorktreeStaysStarted` (`start_integration_test.go:157-164`).
- **An unplaced window is not handed off**: pinned implicitly. `newStartDeps`' terminal returns placing false (`start_test.go:185-188`) and sets no `handPlacement`. The start tests that open windows, such as the one asserting `calls.terminals` at `start_test.go:408-411`, would panic on the nil field if a hand-off happened. This matches the change description's claim.
- **The real child settles each handed window's entry with the handed title and pid**: pinned by `awaitSettledEntry` and the entry check (`start_integration_test.go:169-174`).
- **The `hubFixture` `path` and `primeName` options, and `prime()`**: exercised by the integration test. `lymcwd.NamedWorktree` fails over a wrong hub or prime.
- **`reedcli` retile and window callers moved to `ThisSession()`**: a mechanical change with behaviour unchanged, so no new obligation.

## Findings

**T1**
- severity: MEDIUM
- class: design
- location: `internal/machinecli/start_integration_test.go:144-151`
- summary: The pid a hand-off carries is checked only as `pid &gt; 0`. The removed tier0 test pinned each window's own pid (101 for the prime, 102 for `pay`). The new test would pass if start handed every window the same positive pid, swapped the two windows' pids, or passed some other process's pid.
- why the entry check does not cover it: `entry.PID == call.pid` at line 171 is circular, because the child records whatever pid it was handed.
- evidence: the removed rows in the `003-internal-machinecli.diff` hunk at old lines 312-313; `start_integration_test.go:146-150`.
- Loosened-Check trailer: none of the four commits in the range carries one.
- fix: wrap `kdekit.Opener` in the test so it records the pid it returns for each `dir` or `title`. Then assert each hand-off's pid equals the pid returned for that window.

**T2**
- severity: LOW
- class: design
- location: `internal/testkit/kdekit/kdekit.go:127-142`
- summary: No row pins the absent-key contract `Session` documents: a variable missing from the recording reads as unset, and a program missing from it returns a not-on-PATH error.
- consequence: if `LookPath` answered `("", nil)` for an absent program, `TestRecordings_PassThePlacementChecks` would still pass for a recording that lacks `kscreen-doctor`. A test would then see placing true from a session the real checks refuse.
- evidence: `recordings_test.go:33` only exercises recordings that hold every key.
- fix: add a row that runs `Session(...).PreLaunch(true)` over a recording cut to drop one program, or one variable, and expects the error.

**T3**
- severity: LOW
- class: design
- location: `internal/testkit/kdekit/recordings_test.go:30-31`
- summary: The source check asserts command, date and machine, but not the `plasma` and `kwin` versions. `PATTERN-test-stand-ins` requires the version of the outside thing beside a recording.
- consequence: a recording with no version named passes.
- fix: add `rec.Source.Plasma == "" || rec.Source.KWin == ""` to the condition and to the message.

## Tool calls

1. Grep of the `termwindow` tests for Konsole and `IsKonsole` assertions, and of `start_test.go` for tests that reach the terminal. Neither the diff nor the manifest showed which existing rows exercise `Konsole()` through `resolve`, or which start tests open unplaced windows.
