```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines they touch.

**Per change, the affected set and whether it is covered**

1. `kwinplace.PreLaunch(konsole)` and `kwinplace.OpenWindow(...)` became methods on `Session`, with `ThisSession()` added and `sessionProbe`/`preLaunch` removed.
   - Production callers: `internal/machinecli/cli.go:125`, `internal/reedcli/window.go:38` and `internal/reedcli/retile.go:45`. All three moved to `ThisSession()`, which still uses `os.Getenv` and `exec.LookPath`, so production behaves as before. Covered.
   - Tests: `internal/kwinplace/prelaunch_test.go` moved to the `Session{...}.PreLaunch` form. Covered.
   - Docs: `internal/kwinplace/doc.go:11` was updated. `reedcli/window.go:31-33` names no old form. No `.md`, yaml or spec in the worktree or in `_bolt/_lym/specs` names `PreLaunch`, `kwinplace.OpenWindow` or `sessionProbe`. Covered.
   - Comment: the file header at `internal/kwinplace/prelaunch.go:1` still says it decides "from the opening process's environment". The decision now comes from whatever `Session` the caller hands in, such as a recorded one. Not fully covered (NIT).
2. `termwindow.Konsole(program)` was added and `resolve` now uses it.
   - Callers: `termwindow.go:93` and `kdekit.go:150`. Existing `termwindow_test.go` rows go through `resolve`. Covered.
3. The new kit `internal/testkit/kdekit`.
   - `docs/overview.md:2131` lists it. Covered.
   - `internal/testkit/doc.go` names the kits exempt from the `os/exec` ban. `kdekit` imports neither `os/exec` nor any denied path, so `enforcement_test.go` passes. Covered.
   - `pattern/PATTERN-test-isolation.md` § Testkit says "a kit starts no process … beyond what its imports allow". `kdekit.Opener` starts a process through `termwindow`'s `Launcher.Open` (`termwindow.go:117-119`). That is allowed only because a kit's import of `termwindow` is never checked, so the rule is met only in its weakest reading. See F2.
   - `pattern/PATTERN-test-stand-ins.md` asks for one stand-in per boundary. The desktop-session facts now have two: `kdekit`'s recording, and the hand-written `passing` env map in `kwinplace/prelaunch_test.go:41-50`, which the diff edited and left in place. See F1.
4. `newStartDeps` lost `handPlacement`, the `handOffs` field and the `handOff` type, and `hubFixture` gained `path` and `primeName`.
   - Every reader of `calls.handOffs` was in the removed test. `handOff` moved to `start_integration_test.go`. `wantTerminal` and `startPrimeName` users are unchanged. Covered.
   - Inventory: the `machinecli` rows of `docs/research/no-fake-other-modules/fabric-batten.md:173-181` still list `terminal` as `goes`. That file records the tree at `248543129` and is a dated snapshot that never listed `handPlacement`, so no edit was forced. The summary's claim that "the stand-in inventory lists them" holds for `beamStart`, `terminal`, `openWorkspace` and `desktop`. Covered.
5. `TestStart_HandsEachPlacedWindowToThePlacementChild` moved from tier0 in `start_test.go` to tier1 in `start_integration_test.go`.
   - `testmain_test.go` already calls `HermeticGitEnv` and `tmuxkit.Main`. The file carries the `!windows` platform term and no tier tag. Covered.
6. Commit messages and departures: none of the four commits carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The directive declares no PATTERN changes, so nothing is due. Whether a loosened check needs a trailer belongs to the tests lens.

**Findings**

- **F1 — LOW — consistency** — `internal/kwinplace/prelaunch_test.go:41-50`
  - The desktop-session boundary now has two stand-ins: `kdekit`'s recording, and `prelaunch_test.go`'s own `passing` env and `/bin/&lt;program&gt;` answers.
  - `PATTERN-test-stand-ins` § "Something outside the repository" says "one stand-in per boundary, shared through a kit … or kept in the one package that reaches the thing. No other package writes its own", and that what it answers is "recorded from the real thing, never written by hand".
  - The diff edits this test and leaves its hand-written passing session beside the new recording of the same facts. Its passing base could come from `kdekit.Session(t, kdekit.PlasmaWayland)`, though an import from `kwinplace` tests into a kit that imports `kwinplace` needs checking for a cycle.
  - Evidence: `pattern/PATTERN-test-stand-ins.md:53-57` and `prelaunch_test.go`.
- **F2 — LOW — consistency** — `internal/testkit/kdekit/kdekit.go:147-154`
  - `kdekit.Opener` starts a real process through `termwindow`'s `Launcher.Open` (`exec.Command` plus `proc.Detach`).
  - `PATTERN-test-isolation` § Testkit enforcement says "a kit starts no process … beyond what its imports allow". It bans spawning imports from kits so they cannot hand on a spawn transitively.
  - Neither the kit's doc nor `testkit/doc.go` records that this kit spawns, or bounds it as the doc does for `lymbin`, `tmuxkit` and `llmkit`.
  - Evidence: `pattern/PATTERN-test-isolation.md:181-208`, `termwindow.go:117-124` and `internal/testkit/doc.go:9`.
- **F3 — NIT — consistency** — `internal/kwinplace/prelaunch.go:1`
  - The file header "decides from the opening process's environment whether a window is placed" is now inaccurate, because the decision comes from the `Session` value the caller hands in. It could read "decides from a desktop session's facts whether a window is placed, and opens it."
  - Evidence: `prelaunch.go:1` and `prelaunch.go:34-50`.

**Tool calls**
- Grep of md, yaml and stencil files for the old symbol names, the `machinecli` inventory rows and the testkit docs: the context held no non-Go references or inventory text.
- Read of `fabric-batten.md:165-215`, `internal/testkit/doc.go` and the `kwinplace`/`termwindow` rows of the inventory: needed to judge whether the inventory or the kit doc had to change.
- Grep of `_bolt/_lym/specs` for the old names, and read of `reedcli/window.go:20-40` and the package docs: needed to check specs and nearby comments for stale wording.
