---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttlecli/run.go#runCmd
    summary: The Long help no longer says that a run whose session died stalled on an API error ends died with deathCause api-error and the error in apiError, though the envelope still emits deathCause and no --help or doc explains it
    fix: "In the Long string of runCmd in internal/shuttlecli/run.go, put back one sentence after the api-error sentence of the --model paragraph, such as `A session that died stalled on an API error ends died, deathCause api-error.` To stay within maxLongBytes (2000, cmd/lym/clitree_test.go:169), cut the line `the viewer where it is. --anchor hidden is refused.` down to `the viewer where it is.`, since the --anchor flag help (run.go, the anchor StringVar) and the refusal message both carry the refusal and its reason. Then drop the two matching lines (`A run whose session died ...` and `Its deathCause is ...`) from the cli.go header. Unverified: the Long's byte count after the edit; the clitree test in cmd/lym checks it."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttlecli/cli.go:21
    summary: The six added lines in cli.go's file-level header describe how the run verb behaves, but that header describes the command tree and leaves each verb's details to its own file
    fix: "Remove the six lines from `// A run's repeatable --skill ...` through `// A --anchor hidden run is refused ...` from the header of internal/shuttlecli/cli.go, and add the ones F1 does not put back in the Long help to the file-level header of internal/shuttlecli/run.go, after its first sentence. Apply F3's correction to the skill-retry line as you move it."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/shuttlecli/cli.go:22
    summary: The header says every skill the session did not load is asked for once more and then skipped, but a skill the provider reports unknown, or a load turn that timed out or was unverified, is skipped with a warning without being asked again
    fix: "Replace the line with: `A skill the session reports missing is asked for once more; any skill still unloaded, unknown to the provider, or not confirmed in time is skipped with a logged warning.` Write it at the site F2 moves it to, the run.go header."
  - id: F4
    severity: NIT
    class: consistency
    origin: handler
    location: internal/shuttlecli/cli_test.go#TestRunCmd_FocusFlag
    summary: TestRunCmd_FocusFlag now pins how both --focus and --skill map onto the Spec, so its name describes only half of what it checks
    fix: Rename TestRunCmd_FocusFlag to TestRunCmd_FlagsReachSpec in internal/shuttlecli/cli_test.go, and open its doc comment with the new name.
---

### [MEDIUM] The died/api-error envelope fact is gone from every place a caller reads

**Location:** `internal/shuttlecli/run.go#runCmd`

**Issue:** Commit 3b19d80 cut the sentence "A run whose session died stalled on an API error ends with outcome died, deathCause api-error and the error in apiError." from the Long help to stay under the byte cap.
`RunE` still emits `deathCause` in the envelope (`run.go`, the `fields["deathCause"]` branch).
`docs/overview.md:919-924` covers the `api-error` outcomes but never `deathCause`.
The sentence now lives only in the `cli.go` source header, which no `--help` shows.
A caller that reads the envelope, such as an orch that branches on the outcome, loses the one place that explained the key.
The hidden-anchor reason, the other cut, is still carried by the flag help and the refusal message, so that cut is harmless.

### [LOW] Run-verb behaviour sits in cli.go's file header

**Location:** `internal/shuttlecli/cli.go:21`

**Issue:** The `cli.go` header has a blank line before `package`, so it is the file-level comment of `cli.go`, and the package has no `// Package shuttlecli` doc.
Its existing lines describe the command tree and point to each verb's own file.
The new lines document the `run` verb's skill loading, outcomes and anchor refusal, which `run.go` implements and whose file header covers.

### [LOW] Header misstates which skills are asked for again

**Location:** `internal/shuttlecli/cli.go:22`

**Issue:** `settleLoadTurn` (`internal/shuttleengine/run.go:1111-1135`) returns only `report.Missing` for the retry.
`report.Unknown` is warned and skipped in the first pass.
A load turn with no end read in time, or with an unverified report, also skips its skills without a retry.
The header line says every skill the session did not load is asked for once more.

### [NIT] Test name covers only --focus

**Location:** `internal/shuttlecli/cli_test.go#TestRunCmd_FocusFlag`

**Issue:** The new `SkillsInOrder` row and the `Spec.Skills` assertion on every row belong in this test, since it is the one that drives `runCmd` into a captured `Spec`.
Its name still says it is about `--focus` alone.

## Rejected

None of the forks' findings were rejected.
The handler checked the remaining focus points and found no defect in them:

- Loaded-skill check: the CLI's `Spec.Skills` goes through `Runner.Run` → `start` → `loadSkillsThenPrompt`, the same path every role start takes.
  On that path an engine without `SkillLoader` is refused at start, a missing skill is retried once and an unknown one is skipped with a warning.
  A brokered start carries `Skills` in its request. The record's second Design bullet needs no new code.
- Session scope: `sessionScopeFor` receives `spec.Skills` (`claudeengine.go:329`, `command.go:599`), so `--skill scribe:prose` turns the `scribe` plugin on.
  The Long help and `docs/overview.md` describe this correctly.
- Scope: no stencil, skill or sandbox doc wraps `lym shuttle run` with a skill list, so none needs `--skill`. The reed template already uses `lym shuttle open --skill`.
- Merge danger: the flag is additive. `two-way` and blast radius `shuttlecli` hold.
