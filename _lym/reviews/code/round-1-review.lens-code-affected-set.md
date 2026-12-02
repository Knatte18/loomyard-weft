```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what else calls, reads or asserts it and report what the diff left wrong.

**Per change: what it affects and whether that is covered**

- **`fileText` codex-file case no longer reads `CLAUDE.md`; the `imports` return is gone.**
  - Covered: the callers `Renderer.Render` and `Renderer.Show` (render.go:359); `render_test` rows; `heddleengine/doc.go`; `docs/overview.md:778`; `lym heddle show --help` (verbs.go:354-356).
  - Not covered: the codexengine launch manifest (`claudeFileCandidates` / `claudeFileCandidate`, manifest.go:307-338) still lists a `CLAUDE.md` beside a marked override as `native`. The fixtures that pin that claim are `manifest_test.go:111` and the parity fixture `shuttleparity/seats_test.go:108-110`. Also not covered: `pattern/PATTERN-engine-parity.md:3`.
- **`importrecord.go` deleted (`recordImports`, `recordedImports`, `importRecordPath`, `codex-file-imports.json`).**
  - Covered: no reference remains in code, tests or docs outside `docs/research`. The only remaining `HeddleDirName` users are the lock and the settings record.
  - A stale `codex-file-imports.json` under `.lym` is a never-tracked cache that is now inert, which `PATTERN-lym-files` allows.
- **`RenderRequest.Root` removed.**
  - Covered: every `RenderRequest{` literal is updated (render_test.go, render_integration_test.go, seam.go `requestOf`, verbs.go `renderInto`), and no other package builds one.
- **`CLAUDE.md` removed from the codex-file row's `ReRender` (target.go:79).**
  - Covered: `seam_test` rows `ClaudeMd` / `AnchoredClaudeMd` now expect only `CLAUDE.local.md` to be re-rendered.
- **`Seam.TookIn` no longer re-renders on an import change.**
  - Covered: its doc comment is updated, and `TookInRendersTheCodexFileOnAChangedImport` is removed along with the code.
- **codexengine `claudeFileIsUnread` / `unreadClaudeFiles` comments reworded, behaviour unchanged.**
  - Covered: `instructionfiles_test` rows `ClaudeFileBesideAHeddleRenderedOverrideIsNotNamed` and `...WithAnImport...`; codexengine `doc.go:72-75`; overview.
  - Not covered: the manifest candidate for the same file (see finding 1).
- **Specs and stencils under `_bolt/_lym/specs` and `_bolt/_lym/stencils`:** none name the codex-file render carrying `CLAUDE.md`. Covered.
- **Declared PATTERN changes:** the directive declares none.
- **Commit messages:** a `Root-Cause:` trailer is present on a24e5e6 and names the defect the diff removes. The `seam_test` rows change expectations because the behaviour changed, not to loosen a check, so no `Loosened-Check:` trailer is needed. No `Pattern-Departure:` trailer exists (see finding 2).

**Findings**

1. **BLOCKING · design** · `internal/shuttleengine/codexengine/manifest.go:307-338` (`claudeFileCandidates`, `claudeFileCandidate`)
   - The launch manifest still records the anchor's `CLAUDE.md` beside a heddle-rendered `AGENTS.override.md` as `native`. Codex does not load that file: it reads only the first of `AGENTS.override.md`, `AGENTS.md` and `CLAUDE.md` in a directory (instructionfiles.go:37), and the render no longer carries it.
   - This breaks `PATTERN-engine-parity`'s definition: "A native item is one the provider loads itself".
   - The doc comment's "one Codex reads itself is native" is now false for this file, and `manifest_test.go:111` (`AutonomousSpecWithSkills`) pins the false `native`.
   - Fix: emit `DeliveryOmitted` for a `CLAUDE.md` beside a marked override in workDir, with a reason ("written for Claude Code; heddle's codex-file render holds the instructions for Codex"), and update the test row.
   - Parity is unaffected, because the comparison matches by channel and key whatever the delivery (PATTERN-engine-parity.md:31).
   - Evidence: manifest.go:311-337; manifest_test.go:111; instructionfiles.go:37 and 119-120; shuttleparity/seats_test.go:108-110.

2. **BLOCKING · decision** · `pattern/PATTERN-engine-parity.md:3`
   - The diff makes a Codex session in a heddle-rendered worktree go without the repository `CLAUDE.md` that a Claude session of the same role gets. That contradicts the entry's rule that a session "gets every … instruction file … that a session of the same role gets on another engine".
   - The record's `Added after Discussion` entry orders this, yet the diff lands no PATTERN change and no `Pattern-Departure:` trailer, so the repository's rule document is left contradicting the behaviour.
   - Fix: record the exception, either as an omitted manifest item with its reason (finding 1) plus a sentence in the background file, or by asking the parent for a declared PATTERN change.
   - The fix is outside a pure code fix and is the parent's to rule.
   - Evidence: PATTERN-engine-parity.md:3; decision-record.md:33-37; `git log` of the range (no trailer).

Tool calls:
1. grep of specs and stencils for `AGENTS.override` / `codex-file` with `CLAUDE`, of `shuttleparity` for `CLAUDE.md` and `Marker`, and of codexengine `doc.go` for native/read wording. My context lacked the stencil, spec and parity-fixture readers of the changed behaviour.

I created no throwaway repositories.
