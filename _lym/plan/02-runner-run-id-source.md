# Card 2 — runner-run-id-source

**Create:**
- `plan:internal/shuttleengine#Runner.SetRunIDSource` -> `func (r *Runner) SetRunIDSource(source func() (string, error))`
- `plan:internal/shuttleengine#TestRunner_Start_NamesTheRunDirectoryByItsRunIDSource` -> `func TestRunner_Start_NamesTheRunDirectoryByItsRunIDSource(t *testing.T)`

**Edit:**
- `internal/shuttleengine#Runner`
- `internal/shuttleengine#createRunDir` -> `func createRunDir(root string, newID func() (string, error)) (runID, runDir string, err error)`
- `internal/shuttleengine#Runner.launch`
- `internal/shuttleengine#TestRunState_RoundTrip`

**Uses:**
- `internal/shuttleengine#newRunID`
- `internal/shuttleengine#TestRunner_Start_HappyPath`
- `internal/shuttleengine/doc.go`

**Intent:** Give the runner the run-id source D3 decides, beside `Runner.SetClock`.
`Runner` gains an unexported field `runID func() (string, error)`; its zero value means `newRunID`, so a Runner built by `NewRunner`, `NewDetachedRunner` or by hand keeps today's random run ids.
`SetRunIDSource` sets it, and its doc names it a replay's seam: the source names the run directory that the launch pointer, the settings path and every hook command's events path sit in.
No production caller sets it.
`createRunDir` takes the id source, and `Runner.launch` passes the runner's source, or `newRunID` when it is unset; `TestRunState_RoundTrip`, its one test caller, passes `newRunID`.
A source that fails makes `createRunDir` return `mint run id: <the source's error>`, as a failed `newRunID` does today, and `Runner.launch` returns it as `shuttle: start run: …` with no run directory made.

`TestRunner_Start_NamesTheRunDirectoryByItsRunIDSource` is `tier0` and drives `Runner.Start` over the fakes `TestRunner_Start_HappyPath` builds, in three rows:
an unset source starts two runs and their run directories are two distinct 32-hex-digit names under the run-dir root (the D3 criterion that a runner with no run-id source names each run directory by a fresh id);
a set source returning `"0123456789abcdef0123456789abcdef"` makes the run directory that name, and the settings path the engine is handed sits in it;
a source returning an error fails `Start` with an error naming that error, and the run-dir root holds no directory.
It adds about 0.2 seconds to one `tier0` run.

**ImpactSummary:** One unexported helper re-signed with its one production and one test caller, one new Runner seam no production code sets; run ids are unchanged by default.
