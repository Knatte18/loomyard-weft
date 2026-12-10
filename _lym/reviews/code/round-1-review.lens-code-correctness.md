```yaml
lens: code-correctness
outcome: reported
```

Task: check the correctness of every function and branch the diff adds or changes.

**Functions and branches traced:**

- `overviewText` (`overview.go:124`):
  - Case 1: one store holding entries for `claude-file`, `agents-file`, `agents-prompt`, `claude-file`+`claude-prompt`, `claude-settings` and `board-policy-skill`. Each view gets a row per entry that reaches its targets. The `split-rules` entry gets a row under both AGENT-FILES and SESSION-PROMPTS. An `agents-prompt` entry's "Lands in" reads "System prompt of every claude session and every codex session". The board-policy row's "Lands in" is the skill file path. Correct.
  - Case 2: a view no entry reaches. It gets "No entry reaches it." Correct.
  - Case 3: no orch role reader installed. The index still writes a `## ORCH.md` section with rows, although ORCH.md is not written. In production `cmd/lym/main.go:361` always installs the reader, so this only happens in tests. Correct for production.
- `warningNotes`:
  - Case 1: all warnings empty → "". Correct.
  - Case 2: empty override and a derived warning set → only the derived note. Correct.
- `readBoltLayers`, with `ReadLayers` failing → the error is returned and nothing is written. Correct.
- `reachedTableRows(targets, shown)`:
  - Case 1: `agents-file` with `shown` = {claude-file, codex-file} → both rows. Correct.
  - Case 2: `agents-file` with `shown` = {claude-prompt, codex-prompt} → no rows. Correct.
  - Case 3: empty `shown` → nil. Correct.
- `tableTargets(nil)` → an empty slice. Correct.
- `overviewPlaces(entries, shown)`, filtered per view, then sorted by rows within the view. Correct.
- `targetView.text`:
  - Case 1: CLAUDE-SETTINGS with a derived warning → shows both notes. Correct.
  - Case 2: AGENT-FILES → shows the override note only. Correct.
  - Case 3: `title` is empty only on the ORCH view, whose `body` is nil, so `text` is never called for it. Correct.
- `placesBody`:
  - Case 1: settings view → a single JSON-object place. `objectPlaceText` reads `place.targets[0]`, which is non-empty because places only form from rows that are not empty. Correct.
  - Case 2: no entries → "No entry reaches these targets." Correct.
- `boardPolicyBody`:
  - `LookupTarget(boardPolicySkillTarget)` always succeeds (row in `target.go:104`).
  - `fileText` with an empty anchor: the board-policy target's name is neither `claude-file` nor `codex-file`, so the anchor switch at `render.go:354-375` reads no file. The error is always nil and the panic is unreachable; the comment's claim holds.
  - `fileText` does not filter by condition, which matches "a repository meeting every entry's condition". The operator layer is absent because `readBoltLayers` reads none.
  - `held` false → "No entry reaches the skill." Correct.
- `BoltFiles`:
  - The `view.render` method value binds a copy of `view` at evaluation, so no loop-variable aliasing.
  - A nil `body` → `RenderOrchPrompt`, which writes nothing without a reader and returns (false, nil). Correct.
- `Replayer.Claims`:
  - "AGENT-FILES.md" → true. Correct.
  - "sub/AGENT-FILES.md" → false. Correct.
  - "heddle-lym-override.json" → false. Correct.
- `Replayer.Apply`:
  - Case 1: one render fails → error returned, as before.
  - Case 2: no store change and only CLAUDE-SETTINGS.md changes → `rendered` is true and `Empty` is false. Correct.
  - Case 3: nothing changes → `Empty` is true. Correct.
- `saveLocked`: a render fails partway → returns an error naming that file, with earlier files written and later ones stale. This is the same partial-state contract as before; the way forward is to rerun the verb, which re-renders all files. Correct.
- `renderHeddleFiles`: a render fails → logged and skipped, other files still render, and only changed names are returned. Correct.
- `reconcileHubWide` snapshot:
  - Case 1: a new file absent before → `prior[path] = nil` (`walk.go:752`), and `restoreConfig` removes it on failure (`walk.go:805-808`).
  - Case 2: an existing file → its bytes are restored.
  - Both cases are covered for every new file, the same way as for HEDDLE.md and ORCH.md. Correct.
- `orchPromptText` → `warningNotes(OverrideWarning)` gives the same output as the old inline branch. Correct.

**Findings:** none. No traced function, branch or error path gives a wrong result, swallows or misreports an error, or leaves state inconsistent on a failure path.

The index lists an `ORCH.md` section even when no orch role reader is installed and ORCH.md is not written. That only happens in test binaries, since the lym program always installs the reader (`cmd/lym/main.go:361`), so I don't raise it as a finding.

No throwaway repository was created.

Tool calls:
1. `grep recordConfigChanges -A30 internal/hubreconcile`: to check how the reconcile treats the heddle file paths it now adds to its snapshot. My context had the snapshot and restore code but not this reader. It records events through `configChangeDrafts`, which already handled the two heddle files before this change, so the change adds no new behaviour class.
