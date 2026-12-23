```yaml
lens: code-affected-set
outcome: reported
```

Task: the affected-set lens. For each behaviour the diff changes, I checked what calls, reads, asserts or documents it.

**Affected set per change**

1. **A new agent window also takes a viewer from the untouched shell** (`openOwnWindowLocked`, `KeepViewer`, `--focus=false`)
   - Covered in the diff:
     - the `openOwnWindowLocked` doc comment, the `render.Display` field comment and `reedengine/doc.go` under Focus
     - the `shuttle run` Long text and flag help
     - the `windoworderplan_test.go` rows and the `ownWindowSurvivesItsLifecycle` flow
   - Checked and still true:
     - `followMovesTheAttachedClient`: its last subtest resumes with the agent still live, so no window opens.
     - The scout step in `clientflow_integration_test.go`: the viewer stands on another window.
     - `smoke_drivingsurface_test.go:295-330`: the viewer is on the shell with follow off, but production adds the status strand as an overview (`loomcli/bootstrap.go:37`), which never takes the viewer.
     - `nextOpenRenamesAndMovesAnOldShellWindow`: I saw only a filtered view of its assertions, and none of the lines shown pins the viewer to the shell.
   - Not covered: two refusal texts and two function comments (F1).
2. **`@lym_paused` window and `OpenPausedWindow`**
   - Reconcile ends only `@lym_own` windows and `OpenWindow` reuses only `@lym_hidden` ones, so neither touches it.
   - The status bar gives an unmarked window an ordinary button (`bar.go:117-122`).
   - `relevantWindow` ignores it, so an attach with no live agent or overview window stays on it. Covered.
3. **`createCommandWindowLocked` extracted from `OpenWindowIn`**: the option order, errors and read-back are unchanged. Covered.
4. **`Waiter.NotifyChanges` and the `LymReason` text in `heldLine`**
   - Existing `WaitUncovered` callers leave the flag off and get one line as before.
   - The exact-text tests in `hold_test.go` use entries with no `LymReason`, so they hold. The wait is already listed in `PATTERN-daemon-wakeups`.
   - Not covered: the comments on `Notify` and `heldLine` (F2).
5. **`lym tender held`**
   - Covered: `tendercli/doc.go`, the `Command` comment and the package row at `docs/overview.md:450`.
   - Not covered: the verb list at `docs/overview.md:1135` (F3).
6. **`Deps.RestorePaused` and `ReopenRunWindow`**
   - Covered: the wiring in `dobbydeps.go`, `dobbyengine/doc.go` and `docs/overview.md:1146-1147`.
   - Not covered: `docs/overview.md:2303` still names a resume as the only case that reruns the Open-Window command (F4).
7. **`SCRIBE_NO_SESSION_REMINDER`**
   - The launch, resume and open builders and their exact-line tests are covered, and so is `claudeengine/doc.go`.
   - No other fixture or contract file holds the full line. The hits under `docs/research` are dated reports, so they need no edit.
8. **`dobbydeps.go` ratchet lowered to 1106**: covered.

**Rules**
- Stencil wording: the diff changes no stencil, and my searches of `contracts/` found none that describes the changed behaviour.
- PATTERN changes: none are declared and none are forced.
- Commits: there are no `Pattern-Departure:` trailers. The `Root-Cause:` trailer names the code the fix changes. The park-memory assertion moved into another subtest unchanged.

**Findings**

- **F1. LOW, consistency, `internal/shuttlecli/run.go:135`**
  - Summary: text outside the changed lines still says a keep-viewer strand never moves the viewer.
  - Evidence:
    - `run.go:135`: the `--anchor hidden` refusal says "--focus=false keeps the viewer where it is". `internal/shuttlecli/cli_test.go:132` asserts that text, and the comment at `cli_test.go:525` repeats it.
    - `internal/shuttleengine/spec.go:297`: "with KeepViewer set to leave the viewer where it is".
    - `internal/reedengine/ownwindow.go:529` and `:541`: `newAgentWindowTakesViewerLocked` is documented as deciding whether a new window takes the viewer, but `spawn.go:343` now ORs in a second condition.
  - Fix: add the untouched-shell exception to both messages and the test literal. Reword the two function comments to say they decide from the display and follow state alone.
- **F2. NIT, consistency, `internal/pauserecord/hold.go:40`**
  - Summary: `Notify` is still documented as receiving "the one line a wait writes when it starts", and `heldLine` as rendering the line written "when it starts". Under `NotifyChanges` both also serve later lines.
  - Evidence: `hold.go:40-43` and `hold.go:102-104`, against the notify call in `WaitUncovered`.
  - Fix: say "each line a wait writes" in both.
- **F3. NIT, consistency, `docs/overview.md:1135`**
  - Summary: the tender entry's verb list omits `lym tender held`, while line 450 of the same file lists it.
  - Evidence: `docs/overview.md:450`, `:1135` and `:1147`. Line 1147 does describe the verb.
  - Fix: add it to the list.
- **F4. NIT, consistency, `docs/overview.md:2303`**
  - Summary: "A run resumed past `Open-Window` runs that command again" omits the new second trigger, a fresh dobby start restoring a paused run.
  - Evidence: `docs/overview.md:2303-2305`; `internal/battencli/window.go:54-72`; `internal/beamcli/dobbysessions.go:40`.
  - Fix: name the restore beside the resume, under the same conditions.

**Not verified:** a restored pair now has a reed session, so `lym tender status`, `pause` and `resume` no longer list it under `skipped`. I did not read how `internal/tenderengine` reports or acts on a session whose strands are all down.

**Outside my lens:** the change description names neither test listed under "Changed tests left unrun".

**Tool calls (6)**
1. Searched for the launch variables and viewer wording in docs, contracts and fixtures; the context had only the claudeengine files.
2. Searched for tests that set follow off or `KeepViewer`; the context held only the first part of the flow test.
3. Searched for readers of the window options, and read `relevantWindow` and the two refusal texts; none were in context in full.
4. Searched docs and stencils for paused runs, hub starts and Open-Window; not searched before.
5. Read the rest of the follow flow, the client flow, the loom smoke assertions and the `docs/overview.md` Open-Window text; calls 2 and 4 pointed there.
6. Read the status strand's display and `ReplaceStrand`; needed to tell whether the loom smoke assertion still holds.

I created no throwaway repository.
