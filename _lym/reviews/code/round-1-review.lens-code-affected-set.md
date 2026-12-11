```yaml
lens: code-affected-set
outcome: reported
```

I worked the code-affected-set lens: what the diff's changed signatures, outputs, messages and behaviours force outside the lines it touches.

**Per change: the affected set I found, and whether it is covered**

- **`tenting.Confinement.Check(dir, guarded)`: new signature, new probe script and the `Check.Writable` field.**
  - Covered:
    - Callers: `shuttleengine/tenter.go` `checkTenterStart` (the only production caller) and the `tenterSeams.check` seam type.
    - Test fakes: `fixture_test.go`, `accountrelaunch_test.go` (2 sites), `tenter_test.go`.
    - New `probe_test.go`, `export_test.go` (`CheckOf`, unchanged) and the package doc.
    - The `Check` doc and the `Writable` field doc.
  - Not covered: the `checkTimeout` comment still describes the empty shell line that was removed.
- **`checkTenterStart(tenterPath, guarded)` replaced by `checkSessionStart` at every call site.**
  - Covered: callers `launchWithTenter` (reached from `prepareLaunch`, `open.go:148`, `relaunch.go:66` and `accountrelaunch.go:266`), `TentingChanged` and `tenterAcceptsRestart`. The doc comments of `TentingChanged` and `tenterAcceptsRestart` were updated.
  - Not covered: the shuttle package doc's restart paragraph (`doc.go:76-77`) and the unchanged `restartOnTentingChange` doc (`tentingrestart.go:85-86`). Both still say a refusal leaves the session running.
- **New `Launch.GuardedPaths`.**
  - Covered:
    - Producers: Claude `Prepare` and `OpenLaunch`, and Codex `Prepare`.
    - Reader: `guardedPaths`.
    - Tests: `settings_test.go`, `codexengine/usersetup_test.go` and `tenter_test.go`.
    - Comparisons changed from `==` to `reflect.DeepEqual` in `startup_test.go:76` and `tenter_test.go:46`, because `Launch` now holds a slice.
- **New `UserSetup.PluginTree`.**
  - Covered: written by Claude's `UserSetup`, read by Codex `Prepare`, asserted in `claudeengine/usersetup_test.go` (both rows).
- **New `dotgit.Geometry.ProgramPaths` and its constants.**
  - Covered: its one caller `guardedPaths`, the package doc and the file header.
- **New `Confinement.GrantsFile`.**
  - Covered: its one caller is the refusal message, which the `AWritableGuardedPathStartsNoSession` row asserts.
- **`sharedAccountEntries` now built from constants.**
  - Covered: `accountSettingsFileName` is new, `pluginsDirName` and `instructionFileName` already existed. The values are unchanged.
- **New refusal message for a writable guarded path.**
  - Covered: the `tenter_test.go` row; the notice in `tenterAcceptsRestart` wraps it.
  - Not covered: the restart notice line's wording, which says "its restart into tenter is refused"; that still reads acceptably.
- **Study preamble and README index outcome.**
  - Both are updated in the same diff and keep `status: open`, as PATTERN-research-preamble requires.
  - The wording is checked below.
- **Rule documents.** `PATTERN.md` and `pattern/` carry no entry on tenter's check start. No declared PATTERN changes are rendered, so nothing is owed there.
- **Commit messages.** The range is one commit (`77c091277`). It has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and nothing needs one. Its body matches the diff.
- **Stencils and specs.** None reference the check start or the refusal, and the diff changes none.

**Findings**

1. **MEDIUM · consistency** · `internal/shuttleengine/doc.go:76-77`, and the unchanged `internal/shuttleengine/tentingrestart.go:85-86`
   - Two docs still promise that a refused restart leaves the session running:
     - The package doc says "A restart into tenter gets a check start of tenter before anything is stopped, and a refusal leaves the session running as it is".
     - The `restartOnTentingChange` doc says "a refusal leaves the session running as it is".
   - That no longer holds:
     - The pre-stop check now passes `Launch{}`, so the engine's account paths are probed only at `relaunchUnderAccount` → `prepareLaunch` → `launchWithTenter`.
     - That call comes after `stopForRelaunch` has ended the session's process (`stop.go:118-131`).
     - A writable plugin tree, settings file or credentials file therefore ends the run through `endFailedRelaunch` (`accountrelaunch.go:371-390`), as a strand that died.
   - The diff's own comments in `tentingrestart.go:52-53` and `:151` admit the deferred probe, but the package doc and the `restartOnTentingChange` doc were not updated.

2. **LOW · consistency** · `internal/tenting/tenting.go`, the `checkTimeout` doc comment (the line right after `probeScript`)
   - It reads "bounds a check's tenter start, which ends as soon as its empty shell line does".
   - The diff removed `checkLine = ":"`, and the check now runs `probeScript` over every guarded path, so the reason the comment gives is stale.
   - Evidence: the diff hunk at `tenting.go` @@ -65,8 +67,34, where the context line after `probeScript` still holds the old comment.

3. **LOW · consistency** · `docs/research/llm-code-run-unconfined.md:19-21` and `docs/research/README.md:344-346`
   - Both outcome texts say a launch under tenter is refused when its policy lets it write "the Claude account's plugin tree, settings or credentials", for every session.
   - A Codex session is probed only for the plugin tree:
     - Codex `Prepare` sets `GuardedPaths` to `setup.PluginTree` alone (`codexengine.go:327-339`).
     - The change description says the same under "Design decisions".
   - The outcome therefore overstates what holds for Codex sessions.

Tool calls:
1. A grep for stale descriptions of the check start and the empty shell line, and for other callers of `Check` and tenter docs. My context did not cover the repository-wide set of texts describing the check.
2. A read of `shuttleengine/doc.go:50-85`, plus a grep for `withTenterCheck` users and PATTERN tenter entries. My context had only the diff's hunk of the doc, and not the remaining fixture-seam users.

I created no throwaway repositories.
