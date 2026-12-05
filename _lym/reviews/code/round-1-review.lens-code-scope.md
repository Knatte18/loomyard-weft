```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points and the record's added entry.

**Decisions**
- **G1 (Goal, Idea):** "Give a cold agent's launch a hard context cap." Built by C1, C2 and C3.
- **G2 (Goal, Idea):** "…which the piecer sets below 100k, so the bound holds without the stencil." Built by C4, but only in part: see F1.
- **A1 (Added after Discussion, parent):** wait for full-piecer, then build both halves in this run. Built: both halves land in commit `ae9c7efb7` on a branch based on `1946d5254`, which is the full-piecer follow-up. Nothing more to trace.

**Changes**
- **C1:** `Spec.ContextCap` and its rejection of a negative value (`internal/shuttleengine/spec.go`, plus a `spec_test.go` row). Traces to G1.
- **C2:** Claude realizes the cap as `autoCompactWindow` and refuses a cap below the 100k floor (`claudeengine.go`, `settings.go`, `TestPrepare_ContextCapReachesSettings`). Traces to G1.
  - The `buildSettings` call-site updates in `editrecord_test.go`, `hookcmd_integration_test.go`, `scope_test.go` and `settings_test.go` are forced by C2's new parameter.
- **C3:** Codex realizes the cap as `-c model_auto_compact_token_limit` (`codexengine.go`, `command.go`, the `command_test.go` row). Traces to G1.
- **C4:** `PiecerSpec` sets `ContextCap: piecerContextCap` (100_000), and the piecer test asserts it (`internal/dobbyengine/piecer.go`, `piecer_test.go`). Traces to G2.
- **C5:** The piecer cap is described in `docs/overview.md` and `internal/dobbyengine/doc.go`. Forced by C4: the docs describing the piecer's bounds would otherwise go stale.
- **C6:** Commit `2b6175321` rewords comments that C2 and C3 added (in `claudeengine.go` and `command_test.go`). Forced by C2 and C3.

No change traces to nothing. No decision is left unbuilt, apart from the partial G2 below.

**Findings**

**F1**
- **Severity:** MEDIUM
- **Class:** scope
- **Location:** `internal/dobbyengine/piecer.go:48`
- **Summary:** G2 asks the piecer to set its cap below 100k, but `PiecerSpec` sets it at exactly 100_000.
- **Why it matters:**
  - On the Claude path, the "under 100k" claim rests on Claude Code compacting before the window fills.
  - On the Codex path, `model_auto_compact_token_limit=100000` compacts at the limit, so a piecer whose `beam.piecer` names a Codex model reaches 100k rather than staying below it.
  - The doc and comment claims ("stays under 100k tokens… whatever model beam.piecer names") overstate that path.
  - The literal ask, a cap value below 100k, conflicts with the floor `claudeengine` enforces (`minAutoCompactWindow = 100_000`). So the sound fix is either a per-engine value (below 100k on Codex) or a ruling that 100k satisfies the entry. The record holds no such ruling.
- **Evidence:**
  - `internal/dobbyengine/piecer.go:46-48`
  - `internal/shuttleengine/claudeengine/settings.go` (`minAutoCompactWindow`)
  - `internal/shuttleengine/codexengine/command.go:126-127`
  - `docs/overview.md` (added lines "caps its context at 100k tokens, whatever the model" and "Codex compacts at that token limit")
  - decision record, Goal, Idea

Tool calls:
1. `git show 2b6175321`: to map the comment-reword commit's hunks, since the diff pieces show only the end state and not which commit carried which edit.

No throwaway repositories created.
