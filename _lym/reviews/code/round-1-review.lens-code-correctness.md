```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's changed functions and branches.

**Functions and branches, the case run, and the result**

- `fileText`, `codex-file` case, `render.go:308-316`:
  - With `AGENTS.md` ("repository rules\n") and `CLAUDE.md`, the result is Marker, "repository rules", then the entry texts. `CLAUDE.md` is never read. Correct.
  - With neither file, the result is Marker followed by the texts. Correct.
  - When `AGENTS.md` is unreadable (EACCES), it returns `"", false, err` wrapped as "read AGENTS.md". The error propagates and is not swallowed. Correct.
  - When no entry reaches the target (empty texts), it returns `"", false, nil` before touching either file. Correct.
- `fileText` signature change: `Render` and `Show` (`render.go:359`) both take three values and drop none of the error paths. Correct.
- `Render`, `codex-file` iteration: the `recordImports` warning branch is gone, and there is no failure path left that wrote the file while dropping a warning. Correct.
- `Seam.TookIn`, `seam.go:52-58`:
  - With `ev.Paths=["CLAUDE.md"]` and the anchor at ".", only `claude-file` is selected, because the `codex-file` ReRender is now [`AGENTS.md`, `AGENTS.override.md`]. Correct.
  - With `["src/app/AGENTS.md"]` and the anchor at `src/app`, both targets are selected. Correct.
  - With empty Paths, nothing is selected and no lock is taken. Correct.
  - A malformed leftover `codex-file-imports.json` is no longer read, so the old Warn path is gone and nothing else depends on it. Correct.
- `requestOf` and `RenderRequest` without `Root`: no remaining reader of `Root` (the grep of `RenderRequest{` showed only heddle sites, all updated). Correct.
- `targetTable` `codex-file` row: when `CLAUDE.md` changes, the override is no longer re-rendered, which is right because the render no longer depends on it. Correct.
- `claudeFileIsUnread` and `unreadClaudeFiles` (`instructionfiles.go:112-130`): only the comments changed.
  - With workDir holding a marked override, `CLAUDE.md` and no `AGENTS.md`, the function returns false, so there is no pointer. The decision record wants exactly that.
  - With an unmarked override, it falls through to the `AGENTS.md`/imports checks. Correct.
- `claudeFileCandidates` and `claudeFileCandidate` (`codexengine/manifest.go:311-338`): not edited, but the diff changes their meaning. A `CLAUDE.md` in workDir beside a marked override is not in `unread`, so it is recorded with Delivery `native`. Codex reads only the first file of `codexReadOrder` (`instructionfiles.go:37`): with the override present, it never loads `CLAUDE.md` there. The render no longer carries it either, so the session receives none of it. Wrong.

**Findings**

1. **BLOCKING, design.** Location: `internal/shuttleengine/codexengine/manifest.go:311-338` (`claudeFileCandidates`/`claudeFileCandidate`).
   - Summary: Codex's launch manifest still records the working directory's `CLAUDE.md` beside a heddle-rendered `AGENTS.override.md` as `native`. After this diff, Codex neither reads it (the override wins in `codexReadOrder`) nor receives it through the render. The manifest therefore misreports a delivery the session does not get.
   - Consequences: this breaks `PATTERN-engine-parity`'s definition that "a native item is one the provider loads itself". It also hides the omission from the manifest's `Verdict`, which lists only omitted items.
   - Fix: record that file as `DeliveryOmitted` with a reason, for example "written for Claude Code; heddle's codex-file render holds the instructions written for Codex". Parity still matches by key whatever the delivery. Update the `AutonomousSpecWithSkills` row in `manifest_test.go:111`, which pins `native` for this case.
   - Evidence:
     - `codexengine/manifest.go:337` returns `DeliveryNative` for any file not pointed to.
     - `instructionfiles.go:36-37`: Codex reads the first existing file of override, AGENTS, CLAUDE.
     - `instructionfiles.go:119-120`: a marked override in workDir excludes the file from the pointers.
     - `render.go:308-316`: the render carries no `CLAUDE.md`.
     - `pattern/PATTERN-engine-parity.md:18-20` defines native and omitted.
     - `manifest_test.go:111` pins `native` for this case.

No other correctness findings.

Tool calls: none. Everything needed was already in context. I created no throwaway repositories.
