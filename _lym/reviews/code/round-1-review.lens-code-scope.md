```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the decision that asks for it (code-scope lens).

**Decisions**
- G1 (Goal, operator decision): the codex file never carries `CLAUDE.md`. Built by C1. Supported by C2, C3, C8.
- G2 (Goal, Expected): `AGENTS.override.md` takes the content of `AGENTS.md` when there is one, then lym's entries. Built by C1. Pinned by the `RootAgents` and `BothFiles` rows in C8.
- G3 (Goal, Expected): with no `AGENTS.md`, the render holds only the heddle entries aimed at it. Built by C1. Pinned by the `ClaudeMdAlone` and `NeitherFile` rows in C8.
- G4 (Goal, Seen/operator decision): the fallback documented in `heddleengine/doc.go:14` changes with the code. Built by C4, with C7 as a forced edit.
- G5 (Goal, Why it matters bullet 3): an operator can tell from `lym heddle show --help` where the file's content comes from. Built by C5.
- A1 (Added after Discussion, parent, 2026-12-02): keep the `claudeFileIsUnread` exception and reword it, so Codex in a heddle-rendered worktree gets no `CLAUDE.md`, neither copied nor pointed to. Built by C6. The behaviour itself is unchanged, and the existing rows `ClaudeFileBesideAHeddleRenderedOverrideIsNotNamed` and `ClaudeFileWithAnImportBesideAHeddleRenderedOverrideIsNotNamed` (`instructionfiles_test.go:84`, `:110`) pin it.

**Changes**
- C1: `render.go` `fileText`'s codex-file case reads only `AGENTS.md`, and the import list leaves the return. Traces to G1, G2 and G3.
- C2: deletes `importrecord.go`, removes the import-driven re-render from `seam.go` `TookIn`, drops `RenderRequest.Root` and fixes its callers (`heddlecli/verbs.go` `renderInto`, `seam.go` `requestOf`, the fixtures in `render_test.go` and `render_integration_test.go`). Forced by C1. Once C1 lands, the record has nothing to record, and `Root` had no reader but the record (`importrecord.go:63`, deleted). The deletion goes no further than that: no other symbol is removed.
- C3: `target.go` drops `CLAUDE.md` from the codex-file `ReRender` paths. Forced by C1, since a change to `CLAUDE.md` no longer alters `AGENTS.override.md`.
- C4: `heddleengine/doc.go` restates the codex-file content. Traces to G4.
- C5: `heddlecli/verbs.go` adds to the show help text where the codex-file and claude-file openings come from. Traces to G5. The claude-file clause describes pre-existing behaviour (`render.go:296-307`). It is still within G5, which concerns where "the file's content comes from", and the summary claims it.
- C6: rewords the comments in `codexengine/instructionfiles.go` (`unreadClaudeFiles`, `claudeFileIsUnread`) and adds two lines to `codexengine/doc.go`. Traces to A1.
- C7: `docs/overview.md:778` rewrites the codex-file sentence. Forced by C1 and A1, since the old text described the dropped copy.
- C8: changes tests. In `render_test.go` the codex-file table drops the `ClaudeMdImport` row and changes the expected values of the `ClaudeMdAlone` and `BothFiles` rows. `CodexFileRecordsItsImports` is removed. The rows of `seam_test.go` `ClaudeMd`/`AnchoredClaudeMd` now expect no override, and `TookInRendersTheCodexFileOnAChangedImport` is removed. `heddlecli/cli_integration_test.go` `RenderRecordsTheImportsInsideTheWorktreeRoot` is removed. All of this is forced by C1, C2 and C3.
- C9: commit `a5da1080a` re-breaks comment lines in the changed files. Forced as formatting of the traced edits.

**Findings:** none. Every change traces to a decision or is forced by a traced change, and every decision is built by at least one change.

Outside my lens: `codexengine/manifest.go:337` still records the `CLAUDE.md` beside a heddle-rendered override as `DeliveryNative`, and `manifest_test.go:111` pins that. After A1, Codex does not load that file. This belongs to the affected-set and correctness lenses.

Tool calls: none. My context already held everything the procedure needed.

No throwaway repositories created.
