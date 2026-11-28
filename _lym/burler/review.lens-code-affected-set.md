```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the set found**

| Change | Set found | State |
|---|---|---|
| `Render` also returns `board-data.js` and `board.html` | `RenderToDisk`, `renderOwnerWrite`, the manifest, `render.go` header, `boardengine/doc.go`, `rerender`'s `Short`, tests | covered |
| | `docs/overview.md` board passage | not covered (F3) |
| | `docs/benchmarks/board-performance.md` figures | dated per-revision record, no change owed |
| New `go:embed board.html` | `.gitattributes` LF pins | not covered (F2) |
| `FabricReplay.Claims` claims two more paths | comment, replay file-name comment, `doc.go` `# Replay`, ledger test | covered |
| `Outputs.Labels` | `Config.Outputs`, `TestOutputs` | covered |
| `afterCell` and `noteSectionName` refactor | README renderer and its golden test | covered |
| `Board.Expecting` and a new write-section refusal | `boardCriticalSection` doc, `doc.go` | covered |
| `isRunAgentSession` exported | both callers; no leftover reference | covered |
| New verbs `serve` and `open` | `cli.go` header, `boardcli/doc.go`, audience annotations | covered |
| | `docs/overview.md` board passage | not covered (F3) |
| New package `boardserve` | overview package tree, `doc.go`, testmain | covered |
| | `PATTERN-daemon-wakeups` list and guard list | listed, but the loop breaks the rule (F1) |
| | `PATTERN-code-conventions` named constants | not covered (F4) |
| `RoleBoardServer` | `record.go`, `runproc/doc.go`, `end_test.go` | covered |
| | `subjectPassSpared` comment in `end.go` | not covered (F5) |
| `lymdirs.BoardServeDirName` | single consumer `Paths` | covered |
| `tasks.json` gains `board open`; two new keys | `config.go` and `keybindings.go` comments, overview VS Code passage, vscode and ide tests | covered |
| `BuildWorkspace` signature | both production calls, test, `fabricengine/doc.go` | covered |
| Workspace files gain `tasks` | seam install, `prerunseams_test`, overview, ide checks | covered |
| Commit trailers (`Pattern-Departure` on cards 1, 2, 3 and 8) | each names a temporary `testOnlyCodeAllowed` entry; the net diff leaves none | holds |
| Declared PATTERN changes | none declared | nothing to raise |
| Stencil wording | no stencil changed | nothing to raise |

**Findings**

**F1 — BLOCKING, design.** `internal/boardserve/run.go:179-218`
- **Defect:** `watchBoard` wakes on every fswatch event with no one-second floor. Each wake reads and hashes `board.json`, calls `Replaced()` and checks idle.
- **Rule:** `PATTERN-daemon-wakeups` says an unbounded wait "wakes at most once a second" and "Any periodic wake is at least one second apart". Its other event-driven entries state "never within a second of" the previous wake or attempt.
- **Doc:** the entry the diff adds to `pattern/PATTERN-daemon-wakeups.md` states no floor for events.
- **Effect:** a burst of writes or a replay drives back-to-back wakes. `selfexec.Replaced`'s two-consecutive-checks debounce can then be satisfied almost instantly.
- **Fix:** keep wakes at least a second apart, and coalesce events that arrive inside that second.

**F2 — MEDIUM, design.** `.gitattributes` (no entry for `internal/boardengine/board.html`); `internal/boardengine/viewer.go:15`
- **Defect:** the new embedded asset is not pinned `text eol=lf`.
- **Rule:** `.gitattributes`' own comment requires `go:embed` targets to be byte-deterministic across checkouts.
- **Effect:** an autocrlf checkout builds a binary that renders CRLF `board.html`. Two machines on the same lym version then rewrite and commit the file on each other's writes, against D2's "changes in the Bolt only when a new binary ships a changed viewer".
- **Note:** `server.go:101` normalizes CRLF for the CSP only.

**F3 — LOW, consistency.** `docs/overview.md:464` (the **board** module passage)
- **Defect:** the passage names other board verbs and describes what a write renders, but says nothing of `lym board open`, `lym board serve`, the viewer page, `board-data.js` or `board.html`. The diff adds only a package-tree line and VS Code key text.

**F4 — BLOCKING, consistency** (a listed constraint, so BLOCKING however small). `internal/boardserve/server.go:142`; `internal/vscode/keybindings.go:40-42`
- **Rule:** `PATTERN-code-conventions` "Named constants": a name that can go stale is declared once, never a repeated literal.
- **Loopback address:** `server.go:142` spells `fmt.Sprintf("127.0.0.1:%d", …)` although the same package declares `loopbackAddress(port)` for it (`lifecycle.go:106`). The Host check and the address lym hands out can drift apart.
- **Command name:** the diff adds two more copies of the literal `"workbench.action.tasks.runTask"`, now three, beside the existing `terminalSendSequenceCommand` constant.

**F5 — LOW, consistency.** `internal/runproc/end.go:98-99`
- **Defect:** the `subjectPassSpared` comment says the list holds "the dobby … and the roles that serve the whole hub". `RoleBoardServer` serves the whole hub and is deliberately left out, so the comment is now false.
- **Evidence:** `runproc/doc.go` records the exception; this comment does not.

**Tool calls** (7, one over the limit of 6)
1. grep for task, key and `.gitattributes` descriptions: the manifest held no repo-wide search for the old wording.
2. grep for hub-role and scratch-directory consumers: other enumerators of roles and directory names were not in context.
3. grep for render-output descriptions: docs outside the diff were not read.
4. grep for IDE and workspace-file descriptions: same reason.
5. grep for the board module and daemon passages in the overview and patterns: not read.
6. `sed` of `docs/overview.md` at the board passage: only its diff hunks were in context.
7. head and last commit of `docs/benchmarks/board-performance.md`: its figures were not read.
