```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, tracing what the diff forces outside the lines it touches.

**Affected sets**

| Change | Set found | Covered? |
|---|---|---|
| New render outputs `board-data.js`, `board.html` | render manifest, owner-set write (`renderOwnerWrite` goes through `Render` and `RenderToDisk`), `FabricReplay.Claims` and its test, `boardengine/doc.go`, `render.go` header, `rerender` Short | Covered |
| New `go:embed` asset `board.html` | `.gitattributes` rule that embed targets are pinned to LF; the CSP hash test | **Not covered** (F2) |
| `Render` content now carries the render time | sync commits (the decision record accepts this); `TestViewerPage` compares only the page | Covered |
| `Outputs.Labels` | `Config.Outputs`, `TestOutputs`, owner render; no `//lym:seam` marker on the struct turned up | Covered |
| `isRunAgentSession` → `IsRunAgentSession` | its two in-package callers | Covered |
| `Board.expected` and `StaleEntryError` | `boardCriticalSection`, boardserve, `doc.go` | Covered |
| `BuildWorkspace` signature and workspace `tasks` key | `regenerateHubWorkspace`, its tests, `cmd/lym/main.go`, `prerunseams_test`, `fabricengine/doc.go`, `docs/overview.md` | Covered |
| `tasks.json` two tasks and two new keys | ide and vscode tests, `docs/overview.md`, file headers; no other stale "attach task only" text outside research and benchmark docs, which I excluded | Covered |
| `RoleBoardServer` | `runproc/doc.go`, `record.go`, `end_test`, the anchor change's `EndDobbies`, `end.go` sparing comment | **`end.go` comment stale** (F3) |
| `BoardServeDirName` | `lymdirs` constants and docs, `PATTERN-lym-files` | Covered |
| New unbounded wait `watchBoard` | `daemonwakeups_test` list, `PATTERN-daemon-wakeups` list and its one-second floor | **Floor not met** (F1) |
| New verbs `open` and `serve` | `cli.go` header, `boardcli/doc.go`, audience annotations; the board skill's verb examples need no change for an operator tool | Covered |
| New package `boardserve` | `docs/overview.md` tree | Covered |
| PATTERN declarations and commit trailers | none declared; no `Pattern-Departure:` trailers | Nothing to check |

**Findings**

**F1. BLOCKING, design.** `internal/boardserve/run.go:205-229` (`watchBoard`)
- The new unbounded loop breaks `PATTERN-daemon-wakeups`: it wakes on every `fswatch` event on `board.json` with no one-second floor.
- Each event goes straight to `BoardRevision` (a read and hash of the whole file), `opts.Replaced()` and the idle check, then the loop selects again.
- A burst of board writes, or a Bolt replay rewriting `board.json` commit by commit, wakes it many times a second.
- The rule is "wakes at most once a second" and "Any periodic wake is at least one second apart". Other event-fed loops in the same background list hold "never within a second of a wake's start".
- The diff's own entry in `pattern/PATTERN-daemon-wakeups.md` states no floor for the event path.
- Evidence: `run.go:205-229`; `pattern/PATTERN-daemon-wakeups.md:11-12,108-109`.

**F2. MEDIUM, design.** `internal/boardengine/viewer.go:13` and `.gitattributes`
- `board.html` is a new `go:embed` target with no `text eol=lf` line, although `.gitattributes` states that embed targets are pinned so their bytes do not depend on `core.autocrlf`.
- On a CRLF checkout the binary embeds and renders a CRLF `board.html`. Machines on one lym version then rewrite the committed Bolt file back and forth, against D2.
- `TestServer/Page` hashes the raw page, while `contentSecurityPolicy` hashes it after turning CRLF into LF, so the test would fail on such a checkout.
- Evidence: `.gitattributes` header comment and list; `internal/boardserve/server.go` `contentSecurityPolicy`; the `Page` subtest in `server_test.go`.

**F3. LOW, consistency.** `internal/runproc/end.go:98-100`
- The comment says `subjectPassSpared` holds the dobby "and the roles that serve the whole hub".
- `RoleBoardServer` is a hub-wide role, documented as such in `record.go` and `doc.go`, and it is deliberately not in the list (D11). The comment is now false and invites someone to add it.
- Evidence: `end.go:98-100`; `record.go:50-51`.

**Tool calls**
1. `git grep` for stale task and render text: needed repo-wide search; it failed on pathspec syntax and returned nothing.
2. `git grep` for role, state-dir, workspace-reader and seam consumers: outside the manifest; only the seam part ran, for the same reason.
3. `git grep` for board verb docs and Bolt-root consumers: callers and docs outside the manifest.
4. Rerun of call 1 with working pathspecs: call 1 returned nothing.
5. `git grep` for role, state-dir and board-file consumers, plus `record.go` roles and `lymdirs/doc.go`: not in the manifest.
6. `anchordeps.go`, `anchor.go` and `renderOwnerWrite`: one hop to the code that ends hub-owner processes and writes the render outputs.
