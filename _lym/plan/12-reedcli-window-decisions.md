# Card 12 — reedcli-window-decisions

**Create:**
- `plan:internal/reedcli#placementModeFrom` -> `func placementModeFrom(perTask, placeName, machineMode string) (mode, modeFrom string)`
- `plan:internal/reedcli#windowHubOf` -> `func windowHubOf(l *lymcwd.Location, resolveErr error, board string) (*lymcwd.Location, error)`
- `plan:internal/reedcli#windowTitleFallback` -> `func windowTitleFallback(dir string, resolveErr error) (string, bool)`
- `plan:internal/reedcli#titlePrimeName` -> `func titlePrimeName(primeName string, primeErr error) string`
- `plan:internal/reedcli#retileSlug` -> `func retileSlug(worktree, primeName string) string`
- `plan:internal/reedcli#TestWindowPlacementDecisions` -> `func TestWindowPlacementDecisions(t *testing.T)`

**Edit:**
- `internal/reedcli#windowPlacementMode`
- `internal/reedcli#windowWorktree`
- `internal/reedcli#terminalWindowTitle`
- `internal/reedcli#retileWindowMode`

**Uses:**
- `internal/reedcli/doc.go`

**Intent:**
D3's window decisions of reedcli become pure functions with one tier0 table (D1: they stay in reedcli).
Each takes the values the caller already read and returns the decision; the callers keep every read and log line, in the same order.

- `placementModeFrom` takes the per-task `window_placement` value, the name of the chain place that set it (`chain.Places[source].Name`) and the machine's mode.
  It returns `kwinplace.Mode(perTask, machineMode)` and the log's `modeFrom`:
  the desktop key `of this hub on this machine` for the inheriting value, the per-task key `of the prime` for an empty place name,
  and the per-task key `of <place>` otherwise.
  `windowPlacementMode` keeps its chain and lookup reads and their errors, and asks it.
  It reads `chain.Places[source].Name` only when `source != dobbyengine.TemplateSource`, passing "" otherwise:
  the template answers `TemplateSource`, which is -1 (`internal/dobbyengine/tasksetting.go:307`), and today's switch never indexes it,
  since the template's value is the inheriting one and the inheriting case comes first (`placewindowchild.go:224`).
  `placementModeFrom` likewise tests the inheriting value before it reads the place name.
- `windowHubOf` takes `lymcwd.ResolveWorktree`'s location and error and the location's board directory.
  A resolve error is no worktree, nil and nil; an empty board is no hub, `errNoHub`; otherwise the location.
  `windowWorktree` reads the board only when the resolve succeeded, asks it, keeps its two Debug lines on the matching outcomes,
  and then reads the prime as today.
- `windowTitleFallback` returns `dir`'s base name and true for a resolve error, the title of a directory in no worktree.
  `titlePrimeName` returns "" for an unresolvable prime, so the worktree is titled as a task; otherwise the prime's name.
  `terminalWindowTitle` keeps its Warn line and asks both.
- `retileSlug` returns "" for the prime's worktree, which names the prime to the settings chain, and the worktree's name otherwise.
  `retileWindowMode` asks it.

`TestWindowPlacementDecisions` (tier0, `t.Parallel`) holds one table per function, rows built from literal names and errors and a built `lymcwd.Location`:
the three `modeFrom` sources, the inheriting one with an empty place name as the template gives it, and one row proving the mode passes through from `kwinplace.Mode`,
whose cases are `kwinplace`'s own to test (D7); no worktree, no hub and a hub's worktree; a resolve error and a resolved directory;
a prime error and a prime name; the prime's worktree and a task's.
It takes these cases from `TestPlacementRequestAndRetileWindowMode` and `TestTerminalWindowTitle`, which card 15 folds into the tier1 window flow.
It calls no git and no hub, so it is tier0.
Each new function is called from production, so `PATTERN-test-only-code` holds.
The plan tier0 budget: it adds about 0.05 seconds to one tier0 run.

**ImpactSummary:** four reedcli functions delegate their decision to new pure functions; their signatures, callers, reads and log lines are unchanged.

**Commit:** 12: reedcli: decide window placement, hub, title and retile slug in pure functions with a table
