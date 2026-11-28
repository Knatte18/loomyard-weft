```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over `566528b07..HEAD`.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `EntryRevision`, `BoardRevision`, `hexSHA256` | absent `board.json`, present file | correct |
| `Board.View`, `migrateLoaded`, `buildView` | unmigrated board, missing decision record | correct |
| `viewProjects`, `viewEntry`, `sectionName`, `viewSections`, `designFileName` | done project with open sub-project, unknown dependency, empty body | correct |
| `unmetDependencies`, `afterCell`, `noteSectionName` | dependency absent from the board | correct |
| `renderFiles`, `boardDataScript`, `RenderToDisk` | body holding `</script>` | correct |
| `Outputs` | nil `Labels` | correct |
| `Expecting`, `checkExpected` | empty revision with absent or project slug; removed; changed | correct |
| `FabricReplay.Claims` and `Apply` | commit touching `board.html` or `board-data.js` | correct (ignored, re-rendered) |
| `ServeHTTP`, `serveBoard`, `awaitChange`, `serveFile`, `serveWrite`, CSP, drain | wrong host, empty `after`, unlisted name, oversize body | correct |
| `decodeWriteRequest`, `checkRequest`, `taskStatus` | `null` body, unknown key, empty revision, project slug | correct |
| `runWrite`, `applyWrite` | create, edit, release, draft, undraft, promote | writes correct; warnings dropped (F4) |
| `Run` | lock held, serve failure, idle or replaced exit, in-flight write | correct |
| `watchBoard` | burst of events; watch setup fails | burst wrong (F1); fallback correct |
| `Live`, `ReadState`, `Probe`, `PageAddress` | missing directory, held lock | correct |
| `writeState`, `WriteLauncher`, `hardenFile` | `hardenFile` fails | F7 |
| `runOpen` | live, free, never answers, server exits mid-wait, opener fails or is capped | exit mid-wait wrong (F5) |
| `spawnServer` and `serve` RunE | server fails during startup | error lost (F2) |
| `startOpener`, `refuseRunAgent`, `openCmd` | empty strand, orch strand | correct |
| `workspaceMembers`, `regenerateHubWorkspace` | mark member, unreadable beam anchor | correct |
| `BuildWorkspace` | nil members, settings ending in a comment, reserved names | correct |
| `WorkspaceContent`, `WorkspaceTasks`, `writeWorktreeTasks`, keybindings | `LymBinary` error, empty path | correct |
| `board.html` `safeTarget`, `inline`, `markdown`, `escapeHTML` | `javascript:`, `//host`, fenced HTML | correct |
| `board.html` filters, grouping, `file:` and `http:` modes | no data, no token | correct |
| `board.html` `request` | long poll fails late | wrong (F3) |
| `board.html` `send`, `draftOf` | action succeeds while an older draft exists | wrong (F6, F8) |

**Findings**

**F1. BLOCKING, design.** `internal/boardserve/run.go:179-218` (`watchBoard`).
- Every `fswatch` event on `board.json` wakes the loop at once, with no floor from the previous wake. A burst of writes therefore wakes it many times a second, and each wake hashes the board, wakes the polls and runs the replaced and idle checks.
- This breaks `PATTERN-daemon-wakeups` ("at most once a second") and the record's constraint that the loop "keeps the one-second floor".
- Back-to-back event wakes also call `Replaced()` twice within milliseconds, which defeats its two-consecutive-checks debounce (`internal/selfexec/selfexec.go:104-129`).
- The decision record's carry-over lists `watch-loop-no-one-second-floor`, and the code still has no floor.

**F2. MEDIUM, design.** `internal/boardcli/open.go` (`spawnServer`) and `internal/boardcli/cli.go` (`serveCmd`).
- The child gets only `cmd.Stderr = log`; its stdout is nil, so it is discarded.
- `serve` reports every failure through `outputError(out, …)` to stdout (`cli.go:1396`, `internal/output/output.go:33-40`). The pre-run does the same for a `board.yaml` that does not load.
- Case: `Register`, listen or state write fails, or the config is invalid. The reason reaches no file.
- `open` then waits 15 s and says "did not answer … its log opens with its pid: end that process if it hangs". No process exists, and the log holds only the pid line.
- If the failure comes before the truncation, the log is empty or still names a previous server's pid, which may since have been reused.

**F3. LOW, design.** `internal/boardengine/board.html:833-863` (`request`).
- `deadline` is set when the request starts, not at its first failure, so a long poll's wait of up to 50 s counts against the retry minute.
- A poll that fails at 50 s gets about 10 s of retries.
- A fetch that fails after more than 60 s, for example after the machine sleeps, gets no retry. The page shows the `lym board open` line and stops polling for good.
- D4 and D11 ask for retries over a bounded time before that line.

**F4. LOW, design.** `internal/boardserve/write.go:119-132` (`runWrite`).
- The results of `UpsertTaskReporting` and `PromoteTo` are discarded, including `RecordWarning` and `Siblings`.
- Case: the page edits the body of a Sketch with a stored record, then promotes it. Both answer plain success, and the raddle run is released on a record that may not cover the body.
- The CLI prints that warning and the sibling notice (`cli.go` `promoteCmd`; `internal/boardengine/siblings.go:148-165`).

**F5. LOW, design.** `internal/boardcli/open.go` (`runOpen`).
- Whether to spawn is decided once, before the wait.
- Case: the lock is held at the first `Live`, then the server exits for idleness or a replaced binary before the probe succeeds. A starting server that dies does the same.
- The loop sees a free lock until the bound, never spawns, and refuses with "end that process if it hangs".
- D11 says an `open` during an exit starts a fresh server.

**F6. LOW, design.** `internal/boardengine/board.html:524-525` (`send`).
- Case: a draft starts at r1 and another writer changes the title (r2). The operator then clicks an action such as draft or release, which is sent with r2 and succeeds as r3.
- `draft.revision = answer.entry.revision` moves the old draft to r3. Save then overwrites the other writer's title with no stale refusal and without showing the fresh entry.
- Card 3's wording ("a success replaces it") permits this, but it defeats D8's stale-write refusal.

**F7. NIT, design.** `internal/boardserve/lifecycle.go:75-121` (`writeState`, `WriteLauncher`).
- The token is at its final path before `hardenFile` runs, which on Windows leaves a window without the owner-only DACL.
- If `hardenFile` fails in `WriteLauncher`, a launcher holding the live server's token stays behind unhardened.

**F8. NIT, design.** `internal/boardengine/board.html:402-416, 524-525` (`draftOf`, `send`).
- A draft keeps `kind: "note"` after a successful promote.
- Its edit form therefore offers no `depends_on` for what is now a task, until the draft is dropped by a save or a reload.

**Tool calls**
1. `spawnSync`, `output.Err`, `outputError`: the sync spawn from a long-lived server and where `serve`'s errors go were not in the manifest.
2. `replay.go` claim sites and `IsRunStatus`: the handling of newly claimed paths and the Go rule the page mirrors were not read.
3. `replay.go` `CommitRuns` and `Apply`: needed to see which bucket the two new files fall into.
