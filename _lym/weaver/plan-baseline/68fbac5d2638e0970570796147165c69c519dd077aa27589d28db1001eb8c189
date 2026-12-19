# Card 2 — reedengine-shell-window-fix-table

**Create:**
- `plan:internal/reedengine#shellEpisode` -> `type shellEpisode struct`
- `plan:internal/reedengine#planShellEpisode` -> `func planShellEpisode(failed, episodeOpen, windows bool) shellEpisode`
- `plan:internal/reedengine#TestPlanShellWindowFix` -> `func TestPlanShellWindowFix(t *testing.T)`

**Edit:**
- `internal/reedengine#Engine.ensureShellWindowLocked`

**Uses:**
- `internal/reedengine#planShellWindowFix`
- `internal/reedengine#highestWindow`
- `internal/reedengine#findSessionWindow`
- `internal/reedengine/doc.go`

**After:**
- `1-reedengine-verb-family-call-tests`

**Intent:**
D2's shell-window fix gets its pure functions and one tier0 table.
`planShellWindowFix`, `highestWindow` and `findSessionWindow` in `internal/reedengine/windoworder.go` are pure already and only lack a table.
The one decision still inside `ensureShellWindowLocked` is the failure episode: which log level a repair's outcome takes and whether the episode option is set or cleared.
`planShellEpisode` takes that decision from values already read and returns a `shellEpisode`, whose fields are
`Quiet` (log the failure at Debug), `Open` (log at Warn and set `shellCheckFailedOption`) and `Close` (log at Info and unset it); at most one is set.
Its rule is today's switch: a failure with the episode open or on Windows is `Quiet`; any other failure is `Open`;
no failure with the episode open is `Close`; no failure and no open episode sets nothing.
`ensureShellWindowLocked` passes `failure != nil`, `windows[0].ShellCheckFailed` and `runtime.GOOS == "windows"`, and acts on the result.
Its reads, their order and its tmux calls stay as they are (D2):
card 1's `TestWindowVerbs_TmuxCalls` shell-window subtest pins them and passes unchanged.

`TestPlanShellWindowFix` (tier0, `t.Parallel`) holds two tables over built `[]sessionWindow` values.
The placement rows call `planShellWindowFix`:
a shell window named otherwise is renamed; a shell window behind every non-hidden window is not moved;
a non-hidden window after it moves it behind that window's id; a hidden window after it does not;
a shell window the listing lacks plans nothing; an empty listing plans nothing.
The episode rows call `planShellEpisode` over the eight combinations of its three inputs, each with its literal `shellEpisode`.
Expected values are literals.
`planShellEpisode` is called from production, so `PATTERN-test-only-code` holds.
`windoworder.go` stays far under 1000 lines.
The plan tier0 budget: it adds about 0.05 seconds to one tier0 run.

**ImpactSummary:** one method of `windoworder.go` delegates its episode decision to a new pure function; no caller, signature or tmux call changes.

**Commit:** 2: reedengine: decide the shell-window episode in a pure function with a table
