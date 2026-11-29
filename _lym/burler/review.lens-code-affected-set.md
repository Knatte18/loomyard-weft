```yaml
lens: code-affected-set
outcome: reported
```

**Task:** trace what the diff's changed signatures, outputs and behaviours force outside the touched lines (code-affected-set lens).

## Affected set, per change

| Change | Set found | Covered? |
|---|---|---|
| `Render` also returns `board-data.js` and `board.html` | `RenderToDisk` and manifest, `renderOwnerWrite`, `FabricReplay.Claims`, `boardengine/doc.go`, the `render.go` and `replay.go` headers, `rerender`'s `Short` | Yes. No stale wording found outside them. |
| New `go:embed` asset `board.html` | `.gitattributes` LF pins for embed targets, CSP hashes | **No (F1)** |
| `Outputs.Labels` | `Config.Outputs`, `TestOutputs` (card 1) | Yes |
| `isRunAgentSession` becomes `IsRunAgentSession` | `checkTaskCreation`, `UpsertTaskWithRecord` | Yes |
| `Board.expected` and `StaleEntryError` | `boardCriticalSection`, `doc.go`, the server's `writeFailure` | Yes |
| `BuildWorkspace` gains `members` | its two callers in `hubworkspace.go` | Yes |
| Workspace files gain `tasks` | `fabricengine/doc.go`, `docs/overview.md`, the pre-run install and its test, the `RegenerateHubWorkspace` callers (all reach the process-wide hook) | Yes |
| `tasks.json` gains `board open`, and two keys are added | `config.go` and `keybindings.go` comments, `docs/overview.md`; the search for `reed attach` and `ctrl+alt+a` found no other description of the task set | Yes |
| New hub role `RoleBoardServer` | `runproc/doc.go`, `end.go` (`subjectPassSpared`), `end_test.go`, the anchor change's role list in `fabriccli` | Anchor change not covered (F4) |
| `lymdirs.BoardServeDirName` | `PATTERN-lym-files` needs no new line | Yes |
| New verbs `open` and `serve` | `boardcli/doc.go`, cobra help | Yes. I did not search the help-tree guards beyond `boardcli` tests. |
| New watch loop | `unboundedWaitFiles`, `PATTERN-daemon-wakeups` | Listed, with a punctuation slip (F5) |
| Declared PATTERN changes | none declared | Nothing to land |
| Commit trailers | commit 4 (`PATTERN-tolerant-records`), commit 6 (`PATTERN-child-processes`), commit 9 (`none`) | **F2, F3** |
| Stencils | none changed | Not applicable |

## Findings

**F1. MEDIUM, design.** Location: `.gitattributes` and `internal/boardengine/viewer.go:14`.
- `board.html` is a new `go:embed` target with no `text eol=lf` pin, although `.gitattributes` says embed targets are pinned so their bytes do not depend on `core.autocrlf`.
- A CRLF checkout bakes CRLF into the binary. `contentSecurityPolicy` (`internal/boardserve/csp.go:25`) then hashes the CRLF content, while a browser's HTML parser normalises it to LF before hashing. The inline script and style would be blocked on such a build.
- The rendered `board.html` would also differ between machines.
- The record's Code-Review carry-over lists this as `board-html-not-pinned-to-lf`, and the tree still lacks the pin.
- Evidence: the `.gitattributes` content read in the manifest has no `board.html` line.

**F2. MEDIUM, design.** Location: `internal/boardserve/write.go:87-91`, commit `33a4724dd`.
- The `Pattern-Departure: PATTERN-tolerant-records` trailer names an entry that does not forbid the card's way, so card 4's "refusing an unknown key" was dropped without grounds.
- The entry covers readers of Go-written JSON records (`pattern/PATTERN-tolerant-records.md:3`). `POST /api/write`'s body is an HTTP request that the page's JavaScript writes.
- The guard bans only `DisallowUnknownFields`, and line 12 of the entry says to validate keys some other way where strictness is needed.
- As it stands, an unknown top-level key is silently ignored.

**F3. LOW, consistency.** Location: commit `edc8d6d50`, `internal/boardcli/open.go:231-247`.
- The `Pattern-Departure: PATTERN-child-processes` trailer explains moving `startOpener` out of the platform files, but the entry does not forbid the card's placement.
- Its rule is to log the spawn through `internal/logger`. `opener_linux.go` and `opener_windows.go` could each import the logger and satisfy both the rule and the guard.
- The rubric makes a trailer naming such an entry a finding.

**F4. LOW, design.** Location: `internal/fabriccli/anchor.go:468` and `internal/fabriccli/anchordeps.go:466`.
- The anchor change ends the hub's long-lived processes by an explicit role list (`RolePush`, `RoleSync`, `RoleOrch`, plus the dobbies), and `RoleBoardServer` is not in it.
- A running board server was started in the prime's old anchored directory. It built its config, `ParentOf` and `ValidateSlug` closures from that layout once (`internal/boardcli/serve.go:41-45`, `cli.go` pre-run).
- It would keep serving page writes on the old layout until it idles out, and an open page keeps it alive.
- Limit: I read only the matching lines of the anchor change, not the whole function, so confirm what that list is meant to cover.

**F5. NIT, consistency.** Location: `pattern/PATTERN-daemon-wakeups.md:69`.
- The inserted bullet ends with a period in the middle of a comma-separated list whose other items end with commas.

**Outside my lens, one sentence:** `serve.go` uses a 3 s lock wait and a 30 s poll bound where cards 5 and 4 say five and 50 seconds.

## Tool calls
1. `git grep` for task, key-binding and `isRunAgentSession` wording: the manifest had no repo-wide search. It failed on a bad pathspec and returned nothing.
2. `git grep` for render-output wording and file-set assertions: its first half failed on the same pathspec; the second half showed only unrelated `tasks.json` assertions.
3. `git grep` for runproc roles, directory names and verb enumerations in tests: only the test-verb part ran.
4. `git grep` for workspace-file and ide wording: failed on the same pathspec.
5. `git grep` for `reed attach`, `ctrl+alt+a` and workspace-file descriptions, plus `docs/logging-inventory.md`: descriptions outside the diff were not in context.
6. `git grep` for render wording, runproc role users and `lymdirs` documentation: the anchor change's role list and these documents were not in context.
