```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff `fc668673..HEAD`.

**Cases run**

| Function or branch | Case run | Result |
|---|---|---|
| `buildView` | empty board, note with no types configured, done project, unmet dependency with no handle | correct |
| `EntryRevision`, `View`, `migrateLoaded`, `checkExpected`, `Expecting` | unmigrated board, removed slug, create over an existing slug or a project, handle sent as slug | correct |
| `BoardRevision` | absent file, absent lock directory | correct |
| `renderFiles`, `RenderToDisk`, `Claims`, `unmetDependencies`, `afterCell` | missing decision record, met and unknown dependency | correct |
| `ServeHTTP`, `serveBoard`, `awaitRevisionOtherThan`, `serveFile`, `contentSecurityPolicy` | wrong host or token, `after=""` with no `board.json`, drain, unlisted or nested name | correct |
| `serveWrite` | `null` body, oversized body, View failing or entry gone after a saved write | finding 6 |
| `applyWrite`, `promote`, `changeTaskStatus` | unknown op, empty revision, removed slug, project slug | correct (a stale promote of an already promoted task answers 422, as the plan states) |
| `Run` | lock held, failures after the lock, `Serve` error, exit drain | correct; a serve run by hand gives finding 5 |
| `watchBoard` | closed event channel, early event, read error, idle bound | correct |
| `Live`, `ReadState`, `writeState`, `WriteLauncher`, `Probe`, `hardenFile` | no directory, leftover state, Windows ACL timing | finding 4 |
| `runOpen`, `awaitServer`, `runOpener`, `spawnServer`, `startOpener` | spawned child fails early, opener fails, cap reached | finding 3 |
| `serveBoard` and verb wiring, `refuseViewerCall` | `--board-path`, run agent, second server | correct |
| `regenerateHubWorkspace`, `workspaceMembers`, `BuildWorkspace`, `WorkspaceContent`, `WorkspaceTasks` | no hook, unreadable beam anchor, reserved member, `LymBinary` error | correct |
| `writeWorktreeTasks`, keybindings, runproc role | rewrite, takeover | correct |
| `board.html`: markdown and `safeTarget` | `javascript:`, `//host`, quotes, NUL, unclosed fence | correct |
| `board.html`: editor sync, submit, `offerProjects` | dirty form while its project leaves the list | finding 1 |
| `board.html`: `runAction` | row action while a form holds unsent text | finding 2 |
| `board.html`: `send`, `write`, `follow` | give-up then recovery, lost POST response | findings 7 and 8 |

**Findings**

1. **MEDIUM, design** — `internal/boardengine/board.html` `offerProjects` (lines 344–352, with `fieldsToSend` 396–398). A dirty form can silently move its entry to the root.
   - A form holds unsent text with project `X` selected. Another writer marks `X` done, so `X` leaves `view.projects`.
   - `offerProjects()` rebuilds the options without `X`, and only `keepProject` is re-added. Assigning `value = "X"` then selects nothing, and `values().project` reads `""`.
   - `"" !== base.project`, so Save sends `project: ""`. The entry's revision did not change, so the write is accepted.
   - A newly chosen project that vanishes while `base.project` is `""` is instead dropped without a message.

2. **MEDIUM, design** — `internal/boardengine/board.html` `runAction` (lines 475–483). A row action that succeeds gives a dirty form a newer revision, which bypasses the stale-write refusal (D8).
   - The form is dirty at revision R0. Another writer changes the brief (R1), and `sync` correctly keeps R0.
   - The user clicks `draft` or `release` on the row. It is sent with R1 and succeeds (R2).
   - `editor.revision` becomes R2, while the inputs and `base` still show R0 content, and no fresh box appears.
   - Save is accepted. A brief the user also edited overwrites the other writer's with no refusal.

3. **MEDIUM, design** — `internal/boardcli/open.go` `spawnServer` (lines 395–397) and `awaitServer` (line 356). A spawned server that fails before `Run` leaves its cause nowhere, and the refusal points at a wrong pid.
   - `spawnServer` captures stderr only. The board `PersistentPreRunE` reports a config or cwd failure with `output.Err(cmd.OutOrStdout(), …)` (`cli.go`, the `PersistentPreRunE` block), and the child's stdout is nil.
   - Example: `board.yaml`, or a local config layer in the prime, does not load for `serve`.
   - `Run` is never reached, so the log is not truncated. It is empty, or still opens with an earlier server's pid.
   - After 15s `open` says the log "opens with its pid: way forward: end that process". The operator may then end a reused pid, and never sees the real error.

4. **LOW, design** — `internal/boardserve/state.go` `writeState` and `WriteLauncher` (lines 779–823). On Windows the token file exists with the inherited ACL until `hardenFile` runs after the rename.
   - The comment "the token is at no time readable by others" is false there, since Windows ignores the 0600 mode (D9).
   - A `hardenFile` failure also leaves the token file behind.

5. **LOW, design** — `internal/boardserve/run.go` lines 229–235, with `internal/boardcli/serve.go` `Log: log`.
   - `lym board serve` run by hand from a terminal empties `server.log`, then writes its pid line to the terminal's stderr.
   - The log of the lock holder is then empty, though D11 and `open`'s refusal say it opens with the pid.

6. **NIT, design** — `internal/boardserve/server.go` `serveWrite` (lines 623–628).
   - If `View()` fails after a saved write, the answer is a 500 `ok:false`, so a saved write reads as refused.
   - If another writer removes the entry in between, the answer is `ok:true, entry:null`. The page then throws on `answer.entry.revision` or in `putEntry(null)`.

7. **NIT, design** — `internal/boardengine/board.html` `send` and `showNotice` (lines 111–114, 515–518). Nothing ever hides the "server does not answer" line. After one write gives up and the server recovers, the line stays on a working page.

8. **NIT, design** — `internal/boardengine/board.html` `send` and `write` (lines 503–528). A POST whose response is lost after the save is resent. The resend answers "changed … nothing was written" or "already exists", although the write landed.

**Tool calls**

1. `grep` of `WorkspaceSettings` in `internal/vscode/workspace.go`: the manifest did not hold whether settings are re-encoded before members are spliced after them (no finding).
2. `grep` of claimed-path handling in `internal/boardengine/replay.go`: the manifest held only the `Claims` diff, not `Apply` (no finding).
