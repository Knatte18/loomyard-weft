```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set found, covered or not**

1. **`parentwait.go` deleted** (`awaitParent`, the parent-place poll).
   - `cmd/lym/daemonwakeups_test.go:70` still names `internal/kwinplace/parentwait.go` in `unboundedWaitFiles`. Not covered: the read at line 234 reports `t.Errorf("declared unbounded-wait file … is unreadable")`. That is a test failure for the gate to report, but it is a member of the set the diff leaves wrong.
   - `pattern/PATTERN-daemon-wakeups.md:136-138` still describes "the window placement's wait for the parent window's place in `internal/kwinplace/parentwait.go`". Not covered.
   - `internal/driftengine/judgeparent.go` `awaitParentFindings`: an unrelated symbol with a similar name. Covered (no impact).
2. **`Request` loses `PrimeWorktree`, `ParentTitle` and `ModeOf`, and gains `ParentClients`.**
   - `internal/reedcli/placewindowchild.go` `placementRequest`: covered.
   - `internal/areacli/placewindow.go` `hostPlacementRequest`: covered.
   - `areacli/hostexits_test.go`: covered.
   - `reedcli/placewindowchild_integration_test.go`: covered.
   - kwinplace tests: covered.
   - `retileWindowMode` keeps its one caller, `reedcli/retile.go:69`: covered.
   - `boardengine.ConsoleWindowTitle` keeps its other callers (`ideengine/spawn.go`, `machinecli/start.go`, `battencli/wire.go`, `reedcli/window.go`): covered.
3. **`Anchor`, `StandInAnchor`, `PlanInput.AnchorCounted`/`AnchorFallback` and `Placement.Homeless` removed; `ReportUpdate.Fallback` becomes `Unanchored`.**
   - No reference remains in `internal`, `cmd`, `docs`, `pattern` or `PATTERN.md` (grep).
   - `places.json` keeps its shape: `Unanchored` is an in-memory field, not a stored key.
   - Covered.
4. **New `reedengine.Engine.ClientPIDs`.**
   - Its one caller is `reedcli` `sessionClientPIDs`.
   - The tmux call runs inside reedengine, which is what `PATTERN-reed-panes` and `PATTERN-shell-guard-table` expect.
   - `lymcwd` is used in reedcli (a cli package), not in an engine, so `PATTERN-cwd-resolution` holds.
   - Covered.
5. **`ArmDesktop` now loads the script for every window and joins the plan error with the load error.**
   - Its caller, `reedcli/armwindowchild.go:83`, logs any error and returns `armed`. The log text "the window's desktop was not set before its launch; the window is placed once it shows" stays accurate.
   - `Runner.Arm` and `ArmScript` doc comments were updated.
   - The 200 ms guard is in JS, which the daemon-wakeups scan does not parse (Go only).
   - Covered.
6. **Mode-source log text changes from "on this machine" to "of this hub on this machine".**
   - No test or doc asserts the old string (grep over `internal` for `on this machine"` finds no kwinplace or reedcli assertion).
   - The summary's claim that the machine layer is per hub holds: `configengine/layers.go:177` builds `&lt;Board&gt;/.lym/config/&lt;module&gt;.machine.yaml`, and `configengine/doc.go:43` says the same.
   - Covered.
7. **The `kwinplace/doc.go` package doc was rewritten.** It matches the new behaviour. Covered.
8. **Commit messages and departures.** There are no `Pattern-Departure:` or `Loosened-Check:` trailers in the range. The `Root-Cause:` trailer on 1eb5d3ff1 names the defect: the anchor was the places entry, which the prime never has. Covered.
9. **Declared PATTERN changes.** The directive declares none, so this check raises nothing. Covered.

**Findings**

- **MEDIUM, consistency — `cmd/lym/daemonwakeups_test.go:70`.**
  `unboundedWaitFiles` still lists the deleted `internal/kwinplace/parentwait.go`. The diff removed the only unbounded wait in kwinplace but left its entry in the list that enforces `PATTERN-daemon-wakeups`.
  Evidence: `cmd/lym/daemonwakeups_test.go:70`, and lines 233-237, which error on an unreadable listed file.
  Fix: drop the entry.
- **MEDIUM, consistency — `pattern/PATTERN-daemon-wakeups.md:136-138`.**
  The background file still lists "the window placement's wait for the parent window's place in `internal/kwinplace/parentwait.go`", a wait and a file the diff deletes.
  Under "The repository's own rules", the rule document that describes a changed behaviour must change in the same diff.
  Evidence: `pattern/PATTERN-daemon-wakeups.md:136`.
  Fix: remove the bullet.
- **NIT, consistency — `internal/reedcli/placewindowchild_integration_test.go:238`.**
  The comment "A parent's place reads its worktree's own files…" uses the "parent's place" vocabulary the diff retires. In context it means the settings read for the retile mode, so it is not wrong, only an echo of the removed concept.
  Evidence: `placewindowchild_integration_test.go:238`.
  Optional fix: reword it to "A worktree's mode reads its own files…".

No throwaway repositories created.

Tool calls:
1. Grepped `internal`, `cmd`, `docs`, `pattern`, stencils and specs for removed symbols and retired wording. My context held no repository-wide search for them.
2. Grepped the three hits from call 1 and `PATTERN.md`/`pattern` for kwinplace and placement mentions, to see what each hit was.
3. Read `cmd/lym/daemonwakeups_test.go:40-130`, `PATTERN-daemon-wakeups.md:120-145` and the integration test at lines 230-245. These are stale-list members my context had not read.
4. Grepped `daemonwakeups_test.go` for how it reads listed files, to learn whether a missing file errors.
5. Read `daemonwakeups_test.go:230-242`, which confirms that an unreadable listed file is reported with `t.Errorf`.
