```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I list what calls, reads, asserts or describes it, and whether the diff leaves any of that wrong.

**Per change, the set found:**

1. **`DriverBeatLive` renamed to `DriverLive(DriverRecords, now)`.**
   - The only caller is `battencli/dobbyreads.go:558`, and it is updated.
   - No production or test reference to `DriverBeatLive` is left. The one hit is `docs/research/.../calls.tsv`, a measurement record, so it is exempt.
   - `battenshed/doc.go:70-74` is updated.
   - The comments on `childDriving` at `dobbyreads.go:536-540` are updated.
   - **Not covered:** the exported doc of `dobbyengine/passes.go:71-76` (`RunView.ChildDriving`) still says the beat alone decides liveness. So does `dobbyengine/doc.go:94`. The `driveFacts.beatLive` field and its doc at `battencli/dobbyreadrules.go:15-16`, set at `dobbyreads.go:562`, still say "driver beat". Finding F1.
2. **`HaltQuiet` and `strandSeenSinceNone` now take `DriverRecords`.**
   - The only production caller is `dobbyreads.go:580`, and it is updated.
   - The test caller at `innerrun_halted_test.go:384` is updated.
   - The `HaltQuiet` doc bullet and the `reviveDeadDriver` comment are updated.
   - Covered.
3. **New `DriverRecords.Session` doc, plus the commit message and summary claims about when the hooks write.**
   - These are checked against the writers: claude's `buildSettings` (`claudeengine/settings.go` 569-660) and codex's `hookSettings` and `recordedHookEvents` (`codexengine/command.go`).
   - **Not covered:** the claims say the hooks write "for the session's whole life" and "at … compaction", but the writers bear neither out. Finding F2.
4. **New `shuttleengine.ReadStrandHookActivity`.**
   - The `shuttleengine/doc.go:496` list of files-only readers is updated.
   - The `activity_test.go` file header is updated, and it stays accurate because `TestReadNewestRunEnd` runs in parallel (`activity_test.go:439`).
   - Its doc claims "compaction" for every engine; that is part of F2.
5. **New `childDriverRecords` (shuttle config load and run-dir root).**
   - The repository's rules apply here: PATTERN-code-conventions on named constants.
   - The module name already has a named source, `shuttleengine.ConfigSpec().Name` (used at `strandbroker/handlerfacts.go:64`), backed by `shuttleengine/keynames.go:8` `configModule`.
   - **Not covered:** the diff adds another bare `"shuttle"` literal. Finding F3.
6. **`shedverbs.DriverBeatStale` is now used as the window for session records too.**
   - Its doc at `loopwait.go:39` and `shedverbs/doc.go:90` still holds for the beat it describes.
   - Covered; nothing wrong.
7. **PATTERN entries.**
   - No changes are declared and the diff does not touch `PATTERN.md`.
   - `pattern/PATTERN-lym-files.md:24` names the driver beat only as a file placement, which is unchanged.
   - Covered.
8. **Commit trailers.**
   - The commit has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed for an enhancement entry.
   - Covered.

**Findings:**

- **F1. MEDIUM, consistency.** Location: `internal/dobbyengine/passes.go:71-76`, also `internal/dobbyengine/doc.go:94` and `internal/battencli/dobbyreadrules.go:15-16`.
  - Summary: prose outside the diff still says the driver beat alone decides whether a child drives. It still says "The beat is live only while a loop waiter runs and for the beat's stale window after it."
  - But `childDriving` now also counts the driver session's hook writes, so these docs are false.
  - The `driveFacts.beatLive` field name and its doc ("the child's driver beat is live") misname the fact that `dobbyreads.go:562` now sets from `DriverLive`.
  - Evidence: `passes.go:72,75`, `doc.go:94`, `dobbyreadrules.go:15`, `dobbyreads.go:558-562`.
- **F2. MEDIUM, consistency.** Location: `internal/battenshed/innerrun_haltquiet.go:91-94` (`DriverRecords.Session` doc), `internal/battenshed/doc.go:69`, `internal/shuttleengine/activity.go:183-184`, and the commit message.
  - Summary: the docs say the hooks write the run files "for the session's whole life", and from start "at each prompt, turn end, tool call and compaction". Neither holds on every engine.
  - On both engines, an idle session between turns fires no hook. The summary's own design note admits this: "is idle between turns and fires no hooks". During a long tool call no hook fires either: PostToolUse touches the stamp only after the call ends, and no PreToolUse hook writes it.
  - Codex installs no compaction hook. It records only SessionStart, UserPromptSubmit, Stop and PermissionRequest, and touches the stamp at PostToolUse.
  - Claude also writes at SessionEnd, StopFailure, Notification and PermissionRequest. The docs leave these out, though a SessionEnd write is made as a session ends.
  - The commit message repeats the "whole life" claim.
  - Evidence: `codexengine/command.go` `recordedHookEvents` and `hookSettings`; `claudeengine/settings.go` 588-598 and 644-652; `claudeengine/doc.go:429`.
- **F3. BLOCKING, design.** Location: `internal/battencli/dobbyreads.go:593`.
  - Summary: `shuttleengine.LoadConfig(fabricengine.ConfigDirs(pair), "shuttle")` adds a new bare literal of the shuttle config module name.
  - PATTERN-code-conventions requires one named constant for a name that can go stale, and `shuttleengine.ConfigSpec().Name` already provides it. The existing literals elsewhere are debt, and the rule says a change never adds another.
  - Evidence: `pattern/PATTERN-code-conventions.md:11,29`; `strandbroker/handlerfacts.go:64`; `shuttleengine/keynames.go:8`.

Tool calls:
1. grep of `internal`, `cmd`, `PATTERN.md`, `pattern`, `docs` and the stencils for prose naming the driver beat or `beatLive`. My context held only part of that set.
2. Read of `shedverbs/doc.go` 84-95, `shuttleengine/doc.go` 470-500 and a grep of `codexengine/doc.go` for compaction and SessionEnd, to check the docs that describe the readers and the writers.

I created no throwaway repositories.
