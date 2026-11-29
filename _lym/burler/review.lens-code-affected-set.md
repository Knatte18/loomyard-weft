```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff forces outside the lines it touches.

**Affected sets, per change** (covered / not covered)

1. `BuildWorkspace` gains `members`: both calls in `regenerateHubWorkspace` and `TestBuildWorkspace`. Covered.
2. `isRunAgentSession` → `IsRunAgentSession`: both callers; no stale reference outside a research TSV. Covered.
3. `writeAttachTask` / `assertAttachTaskOnly` replaced: no live references. Covered.
4. `Render` adds `board-data.js` and `board.html`: `RenderToDisk`, `renderOwnerWrite`, replay re-render, `FabricReplay.Claims`, `render.go` header and the `boardengine/doc.go` replay list are covered. Not covered: `.gitattributes` for the new embed (F1), the new `doc.go` sentence (F3), the `docs/overview.md` board entry (F4).
5. `Outputs.Labels`: `Config.Outputs` and `TestOutputs`. Covered.
6. `rerender` `Short`: no test or doc quotes the old text. Covered.
7. New verbs `board open` and `board serve`: command tree, `boardcli/doc.go`, `boardcli`'s `Long`. Not covered: the overview board entry (F4).
8. New package `internal/boardserve`: overview package tree and its `doc.go` are covered. Not covered: values it re-declares from `boardengine` (F2).
9. `RoleBoardServer`: `runproc/doc.go`, `EndSubject` (outside the spared set), end test. Covered.
10. `lymdirs.BoardServeDirName`: sole declarer is `lymdirs`. Covered.
11. New unbounded wait: `unboundedWaitFiles` and the `PATTERN-daemon-wakeups` list. Covered.
12. `tasks.json` and keybindings shape: the overview VS Code passage, vscode tests, ide checks. Covered.
13. Workspace files gain `tasks`: overview, `fabricengine/doc.go`, `cmd/lym` seam test. `PATTERN-cwd-resolution`'s workspace-file clause still holds. Covered, bar the seam comment (F5).
14. `InstallWorkspaceContent` and its temporary test-only allowlist entry: the net diff leaves no entry. Covered.
15. Declared PATTERN changes: none declared. Commit trailers: the one `Loosened-Check` names an allowlist with no net change; there is no `Pattern-Departure` trailer. Nothing to raise.

**Findings**

- **F1. MEDIUM, design.** `.gitattributes` (the go:embed block); the new embed is at `internal/boardengine/viewer.go:14`.
  - `board.html` is a new `go:embed` target and is not pinned `text eol=lf`. The file's own comment says embed targets are pinned so their bytes do not depend on `core.autocrlf`.
  - A CRLF checkout bakes CRLF bytes into the binary. `contentSecurityPolicy` (`internal/boardserve/server.go`) then hashes CRLF script and style text, while a browser normalizes newlines to LF before hashing. The CSP would block the page's own script and style, which is a dead page on a Windows build.
  - Machines with different checkouts would also rewrite `board.html` in the Bolt back and forth.
  - Evidence: `.gitattributes` lines 1–5 and its list, which has no `board.html` row. The browser behaviour comes from the HTML spec and was not driven here.

- **F2. BLOCKING, consistency (`PATTERN-code-conventions`, named constants).** `internal/boardserve/write.go` (`draftStatus`, `staleRemovedFormat`, `staleChangedFormat`) and `internal/boardserve/run.go` (`boardFileName`).
  - `draftStatus = "draft"` re-declares the exported `boardengine.StatusDraft`.
  - `boardFileName = "board.json"` re-declares a name `boardengine` already exports through `BoardFileRel()` (`store.go`).
  - The two stale-refusal formats are copied word for word from `internal/boardengine/expected.go`. A change on one side leaves the server's status-write refusals diverging with nothing to catch it.
  - The rule is "one named constant, declared once and referenced everywhere, never a repeated literal". For the two names it applies squarely; for the messages it is a looser fit.

- **F3. LOW, consistency.** `internal/boardengine/doc.go`, README section (about line 349).
  - The new text says "A write checks that revision before it saves."
  - Only a write on a `Board.Expecting` copy checks it. CLI writes check no revision, as the same file's Concurrency section and D8 state.

- **F4. LOW, consistency.** `docs/overview.md`, the **board** module entry (line 464 onward).
  - The entry that describes the board's user-facing behaviour says nothing of `lym board open`, `lym board serve`, the viewer page, or the `board-data.js` and `board.html` outputs.
  - The diff touched only the package tree and the VS Code passages. The plan cards asked for no more, so this is a doc gap rather than a plan miss.

- **F5. NIT, consistency.** `internal/ideengine/spawn.go:34`.
  - The `LymBinary` comment says it resolves the path "that Spawn and Seed stamp into a worktree's .vscode/ config".
  - `WorkspaceContent` (`internal/ideengine/workspace.go`) now also stamps it into the hub and beam workspace files, on every regeneration by any caller.

**Seen outside this lens:** I noticed nothing further that needs a note here.

**Tool calls** (6)

1. Grep for the old symbol names, the tasks and keybinding docs, and rendered-file mentions: the manifest held no tree-wide references.
2. Grep for `go:embed` targets, role docs, verb docs and workspace-file mentions: consumers outside the diff were not read.
3. Grep for role, workspace and board-verb docs, plus a `boardengine/doc.go` span: the output of call 2 was truncated and the doc paragraphs were unread.
4. `boardengine/doc.go` spans and a pattern grep: the surrounding paragraphs were not in the diff hunks.
5. `docs/overview.md` board entry and grep for the new file and verb names: the diff showed only the changed overview hunks.
6. `LymBinary` seam comment in `ideengine/spawn.go`: that file is not in the production diff.
