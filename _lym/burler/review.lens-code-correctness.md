```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff `6c385002..HEAD`, reviewed read-only.

## What I ran

| Function or branch | Case | Result |
|---|---|---|
| `EntryRevision`, `migrateLoaded`, `Board.View` | unmigrated board, empty board | correct |
| `BoardRevision` | `board.json` absent | returns `""` as specified; the server and page mishandle it (F2) |
| `buildView`, `projection`, `sectionOf`, `waitsOn`, `splitLabels` | no project, done project, unknown dependency | correct |
| `boardDataScript`, `renderFiles` | body with `</script>`; missing decision record | correct |
| `ViewerPage` embed and CSP | CRLF checkout | wrong (F4) |
| `FabricReplay.Claims` and replay re-render | commit touching `board-data.js` | correct |
| `checkExpected`, `Expecting`, `staleEntry` | absent, stale, exists, projection error | correct |
| `ServeHTTP`, token and Host checks, `serveFile` | wrong host, empty name, separator in name | correct |
| `serveBoard`, `awaitChange` | `after=""`, drain | wrong with no `board.json` (F2) |
| `BoardChanged` callers, `NewServer` | two writes interleaved | stale revision possible (F11) |
| `serveWrite`, `decodeWrite`, `checkFields` | `null` body, unknown key | correct |
| `upsert` | create with `kind: "project"`; body edit of a recorded entry | wrong (F5, F7) |
| `promote`, `statusWrite`, the three rules | stale revision, run status | correct to the plan |
| `applyWrite` success | write saved | correct, apart from F7 |
| `Run`, exit sequence | lock held, register failure | lock released correctly; the error is lost (F6) |
| `watchBoard` | burst of events | wrong (F8) |
| `Live`, `ReadState`, `WriteLauncher`, `Probe`, `hardenFile` | absent directory, `View` failing | correct, apart from F10 |
| `runOpen`, `waitOpener`, `launchOpener`, openers | opener fails, cap reached | correct |
| `awaitServer` | probes that time out | bound overrun (F12) |
| `spawnServer`, `serveVerb` | `serve` failing at start | wrong (F6) |
| `refuseRunAgent`, `primeAnchorOf`, `openerCap` | orch, empty, run agent | correct |
| `regenerateHubWorkspace`, `beamWorkspaceMembers` | refusal on a beam, unreadable anchor | correct |
| `workspaceMembers` | hub file member named `lym.generated` | wrong (F9) |
| `BuildWorkspace`, `WorkspaceTasks`, `WorkspaceContent`, `writeWorktreeTasks`, key block | nil members, `LymBinary` error | correct |
| `board.html` `poll`, `fetchJSON` | absent board, `ok:false` answer, lost POST answer | wrong (F2, F3, F13) |
| `board.html` `saveEdit`, `applyBoard`, `renderAll` | live refresh during an edit | wrong (F1, F14) |
| `board.html` `saveEdit` labels, `onAnswer` create | stored order area-then-type; successful create | wrong (F15, F16) |
| `board.html` `safeTarget`, `bodyNode`, filters, tree | `javascript:`, `//host`, unclosed fence | correct |

## Findings

**F1. BLOCKING, design.** `internal/boardengine/board.html` `saveEdit` (lines 440-461), `applyBoard` (326).
A live refresh silently moves an open edit onto the new revision, so the stale-write check never fires.
The operator types a body draft at revision r1, another writer changes the body, and the long poll replaces `state.board`.
Save then sends `knownEntry(slug).revision`, now r2, with the old draft, and overwrites the other write.
The draft needs to keep the revision it was started on (D8; the Goal's stale-write refusal).

**F2. MEDIUM, design.** `board.html` `poll` (305-324), `internal/boardserve/server.go` `awaitChange` (`after == ""` returns at once).
With no `board.json`, the revision is `""`, the page keeps `state.revision` empty and calls `poll()` again immediately, with no delay.
The server answers each at once, so page and server busy-loop.
The same happens if `board.json` disappears later: `answer.revision || state.revision` keeps the old value, which never matches.

**F3. MEDIUM, design.** `board.html` `poll` (312-315).
Any `{"ok":false}` answer ends the poll chain for good.
One transient `View` error (500 from `serveBoard`) stops live refresh until a reload, with no backoff retry as D11 asks.

**F4. MEDIUM, design.** `.gitattributes`, `internal/boardengine/viewer.go:14`.
`board.html` is embedded and not pinned `eol=lf`, although the file pins other `go:embed` targets for this reason.
On an autocrlf checkout the CSP hashes cover CRLF bytes, while the browser hashes the newline-normalized text.
The script and style are then blocked and the served page is dead.

**F5. MEDIUM, design.** `internal/boardserve/write.go` `opFields` and `upsert`.
`create` accepts any `kind` value, and `NewTask` (`task.go:410`) takes `"project"`, so the page API creates projects.
`edit` also accepts a project slug.
D10 allows a task or a note only, and Scope Out excludes project create and edit.

**F6. MEDIUM, design.** `internal/boardcli/open.go` `spawnServer` (only `cmd.Stderr` set), `serve.go` `serveVerb`.
`serve` reports every failure (config load, register, bind, state write) through `outputError` to stdout, which the spawn sends to the null device.
The log stays empty, or keeps the previous server's content when the failure precedes `startLog`.
`open` then says the log "opens with its pid" and tells the operator to end that process, which may be a dead or reused pid.

**F7. MEDIUM, design.** `write.go` `upsert` and `promote` (`_, err :=`).
The `RecordWarning` that `UpsertTaskReporting` and `PromoteTo` return is dropped.
Editing the body of an entry with a stored decision record, or promoting a changed Sketch, shows "Saved." with no hint that the run will not see the change.
The CLI prints this warning.

**F8. BLOCKING, design.** `internal/boardserve/run.go` `watchBoard` (the `case _, live := <-events` path).
An event wakes the loop with no one-second floor, so a burst of board writes reads and wakes many times a second (`PATTERN-daemon-wakeups`).
Each wake also calls `opts.Replaced()`, whose two-sighting rule (`selfexec.changedTwice`) then spans milliseconds.
A binary still being written can therefore read as replaced.

**F9. MEDIUM, design.** `internal/fabricengine/hubworkspace.go:126`.
The `&& beam != ""` condition lets a hub-file member named `lym.generated` through and writes it, putting the beam-file mark on the hub's own file.
D6, its acceptance criterion and card 8 refuse that name without condition.

**F10. LOW, design.** `internal/boardserve/state.go` `Probe`, `open.go` `awaitServer`.
A healthy server whose `View` fails (corrupt or newer-version `board.json`) answers 500, so `Probe` is false.
`open` then reports that the server did not answer and suggests ending it, hiding the board error.

**F11. LOW, design.** `write.go` `applyWrite` (`BoardRevision` then `BoardChanged`) and `run.go` `watchBoard`.
`applyWrite` can read r1, the watcher can then set r2 and record `known = r2`, and `applyWrite` then stores r1.
The server keeps r1 until another change, so a page holding the r1 view long-polls without seeing r2.
`NewServer` and `watchBoard` reading the revision separately leaves a similar startup window.

**F12. LOW, design.** `open.go` `awaitServer`.
`waited` counts only the sleeps, not the probes (up to 2 s each).
The 15 s bound can stretch to about 45 s, and the refusal still names 15 s.

**F13. LOW, design.** `board.html` `fetchJSON` used by `send`.
A POST whose answer is lost is sent again.
If the first attempt saved, the retry gets "already exists" or "changed since the page read it", so a successful write is reported as refused.

**F14. MEDIUM, design.** `board.html` `applyBoard` / `renderAll`.
Every live refresh rebuilds the forms, so the field the operator is typing in loses focus and caret on any other board write.

**F15. LOW, design.** `board.html` `saveEdit` (line 449).
Labels are re-sent as `types.concat(areas)`, which rewrites the stored order on any save.
On a run-held entry `scopeChanged` compares labels in order (`runlock.go`), so a save that changed no locked field can be refused.

**F16. LOW, design.** `board.html` `onAnswer` (412-415), `renderCreate`.
A successful create closes the form, and `renderCreate` shows the message only while the form is open.
"Saved." never appears then, and shows stale when the form is reopened.

## Tool calls (3)

1. `grep`/`sed` of `internal/boardengine/replay.go`: how replay treats the newly claimed files was not in context.
2. `grep` of `NewTask`, `ApplyPatch` and `validateUpsertFields`: the manifest held `Store.UpsertTask` but not these.
3. `sed` of `NewTask` and `ApplyPatch` in `task.go`: the first search showed only their line numbers, and I needed the bodies to confirm `kind` and `project` handling.
