```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff forces outside the lines it touches.

**Per change: the set found, and whether it is covered**

| Change | Set | Covered |
|---|---|---|
| `board-data.js` and `board.html` as render outputs | `Render` and `renderFiles` | yes |
| | `RenderToDisk` manifest, owner-set write, replay re-render, `FabricReplay.Claims` | yes |
| | boardengine `doc.go` (README and Replay sections), `render.go` and `replay.go` headers, `rerender` `Short` | yes |
| | `.gitattributes` | yes |
| | `docs/overview.md` board bullet | **no** (finding 3) |
| `Outputs.Labels` | `Config.Outputs`, `TestOutputs`; every production render uses `cfg.Outputs()` | yes |
| `unmetDependencies` / `afterCell` | README output | yes |
| `migrateLoaded`, `Expecting`, `StaleEntryError` | `boardCriticalSection`, boardengine `doc.go` | yes |
| `isRunAgentSession` → `IsRunAgentSession` | both in-package callers | yes |
| New package `boardserve` | `docs/overview.md` package tree, `unboundedWaitFiles`, `pattern/PATTERN-daemon-wakeups.md`, `lymdirs` constant | yes |
| `RoleBoardServer` | runproc `doc.go` role list | partly (finding 1) |
| | `subjectPassSpared` comment | **no** (finding 2) |
| | `end_test` | yes |
| | anchor-change `EndDobbies`: ends it, and the next `open` restarts it | no change needed |
| `open` and `serve` verbs | boardcli `doc.go`, help text, audiences | yes |
| | `docs/overview.md` board bullet | **no** (finding 3) |
| Worktree tasks and keys | config, keybindings and ideengine tests, vscode file headers, `docs/overview.md` VS Code passage | yes |
| `BuildWorkspace` signature | both `regenerateHubWorkspace` calls, `TestBuildWorkspace` | yes |
| Workspace-content seam and `tasks` member | fabricengine `doc.go`, `main.go`, `prerunseams_test`, `docs/overview.md`, `LymBinary` comment | yes |
| Declared PATTERN changes | none declared; `PATTERN.md` unchanged | n/a |
| Commit trailers | no `Pattern-Departure`; the `Loosened-Check` allowlist entries leave no net diff | yes |
| Stencils | none changed, and the searches found no stencil or spec naming the changed outputs | n/a |

**Findings**

1. **LOW, consistency.** `internal/runproc/doc.go:9`
   - The role list now names three hub roles (`RoleSync`, `RoleSlackRelay`, `RoleBoardServer`), but the next sentence still reads "`RoleAdopt` is a third". It is now a fourth.
   - Evidence: `internal/runproc/doc.go:9-10`, in the diff hunk and its context line.

2. **LOW, consistency.** `internal/runproc/end.go:98-100`
   - The `subjectPassSpared` comment says the list holds the dobby "and the roles that serve the whole hub".
   - The board server is a hub-level role, registered under `HubOwner`, and is deliberately left out of the list, so the comment is now false.
   - A reader following it could add `RoleBoardServer` to the spared list, against D11.
   - Evidence: `internal/runproc/end.go:98-100`; `internal/runproc/record.go`, the `RoleBoardServer` comment "the hub's board server".

3. **LOW, consistency.** `docs/overview.md:464-495`
   - The **board** module bullet describes the module's verbs and rendered files but was not updated.
   - It says nothing of `lym board open` or `lym board serve`, the viewer page, `board-data.js` or `board.html`.
   - The diff updates only the package tree and the VS Code passage, so the new user-facing surface is described nowhere in the module's own entry.
   - Evidence: `docs/overview.md:464-500`; the `docs/overview.md` hunks in the diff.

**Tool calls (5)**

1. Searched role consumers, the `lymdirs` doc and board verb lists: the manifest had only `subjectPassSpared` and `Register`.
2. Searched docs, specs and stencils for render-output and VS Code task enumerations: the manifest lacked a search of those trees for them.
3. Read the anchor-change process ending, searched `docs/overview.md` for board text and read `TrackedFileLockPath`: these are callers and a helper outside the manifest.
4. Read the `docs/overview.md` board bullet and searched specs and plugins for board output names: the manifest held only the diff hunks of that doc.
5. Searched `replay.go` for other uses of the claimed-file set and for stale render comments: the manifest held only the `replay.go` diff.
