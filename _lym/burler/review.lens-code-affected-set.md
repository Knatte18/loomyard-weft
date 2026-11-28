```yaml
lens: code-affected-set
outcome: reported
```

Task: `code-affected-set` lens — what the diff forces outside the lines it touches.

**Per change, the set found**

1. **Render adds `board-data.js` and `board.html`**
   - Covered: `RenderToDisk` and its manifest, `renderOwnerWrite` (names come from `Render`), `FabricReplay.Claims` and `Apply` (neither new file enters a merge case; both are re-rendered), `rerender`'s `Short`, `boardengine/doc.go`, the `render.go` and `replay.go` comments, `.gitattributes`, tests.
   - Not covered: the board skill's no-direct-read rule (F3).
2. **`Outputs.Labels`**: `Config.Outputs` and `TestOutputs` are covered.
3. **`boardCriticalSection` gets `migrateLoaded` and `checkExpected`**: CLI boards carry no expectation. Covered.
4. **`isRunAgentSession` becomes `IsRunAgentSession`**: the two callers shown in the diff are updated. Covered.
5. **`BoardStoreFile`, `noteSectionName`, `unmetDependencies`**: internal users are covered.
6. **New package `boardserve`**: the `docs/overview.md` tree line, `testmain_test.go` and the daemon-wakeups list (guard and pattern file) are covered.
7. **Verbs `board open` and `serve`**: `boardcli/doc.go` and help are covered; no skill lists the verbs exhaustively. The `config` comment in `cli.go` is stale (F5).
8. **Opener spawn**: `PATTERN-child-processes` is not met (F1). The server spawn is covered.
9. **`RoleBoardServer`**: `runproc/doc.go`, the `EndSubject` test and `subjectPassSpared` are covered. The anchor change ends it with the hub's other roles, which is fine since it rereads the layout on restart.
10. **`lymdirs.BoardServeDirName`**: covered.
11. **`BuildWorkspace` signature and member splice**: both callers, `markBeamWorkspace`, tests and `fabricengine/doc.go` are covered.
12. **`tasks.json` and keybindings**: `WriteConfig` and file comments, `docs/overview.md`, `vscode` and `ideengine` tests, and the `LymBinary` comment are covered. The schema-version literal is now duplicated (F4).
13. **Workspace-content hook**: `main.go`, `prerunseams_test.go` and `docs/overview.md` are covered.
14. **`testonlycode_linux_test.go` comment**: it disagrees with `PATTERN-test-only-code` (F2).
15. **PATTERN changes and trailers**: no declared changes. The daemon-wakeups background line matches the code. The three `Pattern-Departure: PATTERN-test-only-code` trailers cover temporary allowlist entries that no longer exist at HEAD. No `Root-Cause` or `Loosened-Check` trailer is needed on what I saw.

**Findings**

**F1. BLOCKING, design.** `internal/boardcli/opener_linux.go:105-114` (same in `opener_windows.go`), with `internal/boardcli/viewer.go` `runOpener`.
- The opener is waited on through `cmd.Wait`, but its exit is never logged; only the spawn is.
- `PATTERN-child-processes` says a spawn "logs its teardown wherever it waits for one". Its spawn-only exemption covers `proc.Reap` spawns, and the opener does not use `proc.Reap`.
- A successful exit, a failed exit and an opener left running at the cap all leave no log line.
- Evidence: `pattern/PATTERN-child-processes.md:10-12`; `opener_linux.go` in the diff.

**F2. MEDIUM, scope.** `cmd/lym/testonlycode_linux_test.go:47-48`.
- The diff leaves a new comment licensing "temporary" allowlist entries "for a function whose production caller is not written yet".
- No such entry remains at HEAD (grep for `temporary|boardengine` hits only these two lines).
- `PATTERN-test-only-code` admits no temporary entry: an entry's reason names the tests it serves or what the analysis cannot see. The comment is a leftover from cards 1 to 3 that states a rule the PATTERN does not carry, with no declared PATTERN change.
- Evidence: the diff hunk; `pattern/PATTERN-test-only-code.md:22-29`.

**F3. LOW, consistency.** `plugins/ly/skills/board/SKILL.md:12`.
- The rule reads "Never read, grep or edit the board's JSON files in the Bolt checkout or the rendered README directly."
- The Bolt checkout now also holds `board-data.js`, a rendered file with every entry and body, and `board.html`. The rule's list names neither, so an agent can read `board-data.js` instead of using `lym board`.
- Evidence: SKILL.md:12; `internal/boardengine/view.go` `boardDataScript`.

**F4. NIT, consistency (the handler should judge whether this is a constraint breach).** `internal/vscode/workspace.go:92`.
- The diff adds a second `"2.0.0"` tasks-schema literal (the first is `config.go:188`), plus a second bare `"lym"` fallback and a copy of `reed attach`'s presentation map.
- `PATTERN-code-conventions` asks for one named constant for "a name or path that can go stale". Under that entry the `"lym"` fallback is the closest fit; if it counts, the rubric makes it BLOCKING.

**F5. NIT, consistency.** `internal/boardcli/cli.go`, the comment above `var config boardengine.Config`.
- It says "the labels verb reads its Types and Labels"; `serve` now also reads `config`, passing it to `serveBoardPage`.

**Tool calls**
1. Grep for task, keybinding, rendered-file and hub-role mentions, and `lymdirs/doc.go`: the manifest held no search for outside mentions.
2. `rerender` block, board skill, creel spawn logs, allowlist, `"2.0.0"` and ide docs: none of these were in context.
3. `fabriccli/anchor.go` and `anchordeps.go` role filters, plus `docs/overview.md` mentions: these are other consumers of hub roles that the manifest lacked.
4. Grep of `replay.go` classification and `Claims` callers: only the `Claims` hunk was in context.
5. `replay.go` `CommitRuns` and `Apply` bodies: needed to see how the newly claimed paths are handled.
6. Grep for rules forbidding direct reads of board files: needed to find every copy of the rule behind F3.
