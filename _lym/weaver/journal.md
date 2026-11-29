## Batch 01-board-view-projection, attempt 1

Card 1 (board-view-projection) is committed as cab0182bf. Card gate and batch gate pass.
FabricReplay.Claims claims board-data.js here, not in card 3; card 3 adds only board.html.
Board.View, buildView and BoardRevision are allowlisted in testOnlyCodeAllowed (cmd/lym/testonlycode_linux_test.go).
Card 4 calls them from boardserve, so remove those three entries then, or RequireNoStale fails.
The card's test TestRenderBoardData lives in internal/boardengine/view_test.go, a new file.

## Batch 02-entry-revision-check, attempt 1

Card 2 added Board.Expecting, the write section's revision check (expected.go) and StaleEntryError; boardCriticalSection calls it after the load migrations.
Board.Expecting is reached only from tests until card 4's board server calls it: remove its entry from testOnlyCodeAllowed (cmd/lym/testonlycode_linux_test.go) when card 4 lands, or the guard fails.
buildView left that allowlist, since the write section now reaches it; BoardRevision and Board.View stay allowlisted until card 4 too.
The card gate does not run the test-only code guard; the batch gate does, so check a new test-reached function against that allowlist before the batch gate.

## Batch 03-viewer-page-asset, attempt 1

Card 3 (viewer-page-asset) is committed as 8600aa8cd, with fix 34c326a31; the card gate and the batch gate pass.
board.html is embedded in internal/boardengine/viewer.go as BoardPageFile; Render writes it through ViewerPage(), which the test-only-code guard needs.
FabricReplay.Claims claims board.html only: card 1 already claims board-data.js.
The page sends depends_on only once the operator edits the field, since the projection carries waits_on as handles, not slugs; card 4 must decide what an edit without depends_on means.
The page reads the token from the fragment as #t=<token>; the launcher (card 5) must write that form, and card 4 must serve the route paths the page spells: /api/board, /api/write and /file/.
The page's in-browser behaviour is unrun; it is a review check.

## Batch 04-board-server-routes, attempt 1

Card 4 landed as 2591a13c7, with the batch-gate fix 59350146c.
The batch gate's fabric-vocabulary guard rejects the fabric-sense phrase "host" in every production file, so comments say "loopback address", never "Host header"; the card gate does not run that guard.
testOnlyCodeAllowed keeps Board.View, BoardRevision and Board.Expecting: boardserve is not reached from main until card 6, and the guard passes with those entries in place. Card 2's note that card 4 removes them is wrong.
Write requests refuse unknown keys with a manual key check in decodeWrite, because the tolerant-records scan bans DisallowUnknownFields.
BoardChanged(revision) stores the revision and wakes long polls; applyWrite calls it after each successful write. Card 5's watch loop calls it on a change; beginDrain and lastAPIRequest are unexported and for card 5 to call.
The status writes (release, draft, undraft) build their stale refusal from the view, repeating boardengine's stale wording in write.go (staleRemovedFormat, staleChangedFormat); exporting boardengine's wording would remove the repeat.
Create has no view pre-check; the write section refuses an existing slug and answers its fresh entry.
An edit that omits depends_on passes no depends_on key to UpsertTaskReporting; whether the store keeps the stored list in that case was not checked here.

## Batch 05-board-server-lifecycle, attempt 1

Card 5 (boardserve lifecycle) is committed as 818df2aad; the card gate and the batch gate (tier0 and tier1, guard included) pass.
The launcher writes the token as the fragment parameter `#t=<token>`, not the bare `#<token>` the card's Intent names:
the page reads the fragment through URLSearchParams and takes `t`. Card 6's launcher path goes through WriteLauncher, so it inherits this.
Run takes its lock on server.lock and reads or writes the state file under state.lock (StatePaths.StateLock), since ReadJSON on the held server.lock would block.
Options.Watch takes boardserve's EventSource interface, not *fswatch.Watcher, so tests can inject events.
Card 6's production wiring must wrap fswatch.Watch and return a nil EventSource on error, never a typed nil.
Options.Log is written in append mode, and Run empties paths.Log itself before its first line.
Run is not yet reached from main; the test-only-code guard passed without allowlist entries, so card 6 adds none to remove.
Probe returns bool, and Live, ReadState and Paths are the names the card gives.
The state directory is BoardServeDirName = "board-serve" under the hub's board-level .lym.

## Batch 06-board-serve-open-verbs, attempt 1

Card 6 added lym board open and lym board serve, the opener seam and the board server's runproc role.
Commit e03956980; the card gate and the batch gate pass (tier0 and tier1, guard steps included).
Windows: GOOS=windows go vet ./internal/boardcli passes. The Windows opener is compiled, never run.
The batch gate's spawn-observability guard checks each file that calls exec.Command, not the package: a platform file that spawns must import internal/logger.
The lint-comments cold fixer rewrapped comments in internal/boardcli open.go, open_test.go, opener_windows.go, serveopen_test.go and doc.go during the card gate. Read those files again before editing them.
testOnlyCodeAllowed lost its BoardRevision, Board.View and Board.Expecting entries, since boardserve is now reached from main.
runproc gained RoleBoardServer ("board-server"), outside subjectPassSpared, so EndSubject ends it; the HubOwner case of TestEndSubject_EndsTheRunsThenTheSubjectAndItsDobbyLast pins it.
hubforge.CopyHub refuses a shape with pairs outside Shapes(); a tier1 test with a pair uses hubforge.NewHub and AddPair.
The in-browser behaviour of the page and the real xdg-open path are unrun; the tier1 test uses a stub xdg-open on PATH.
Card 7's vscode tasks call `lym board open`, which needs a worktree of the hub; under --board-path it refuses.

## Batch 07-vscode-tasks-and-keys, attempt 1

Card 7 changes two tests the card's Edit list does not name: TestWriteConfigFallsBackToBareName and TestWriteConfigLeavesUndecodableSettingsAlone asserted one task and now expect two.
Any later card that adds a task to tasks.json must check the task-count asserts in internal/vscode/config_test.go.
assertWorktreeTasks in internal/ideengine replaces assertAttachTaskOnly; card 9 should call it, not the old helper.
The card gate's cold fixer reworded three comments for lint-comments; the batch gate then passed.

## Batch 08-workspace-content-seam, attempt 1

Card 8 (workspace-content seam) is committed as 925ed4fec, with fix e38391f29; the card gate and the batch gate pass (tier0 and tier1, guard steps included).
`fabricengine.InstallWorkspaceContent` has no production caller until card 9 installs the ide hook from `main`;
it is allowlisted in `testOnlyCodeAllowed` (cmd/lym/testonlycode_linux_test.go), and card 9 must remove that entry when it wires `main`, or the guard fails.
The card gate does not run the test-only-code guard, so a new production function reached only from tests fails at the batch gate.
`vscode.BuildWorkspace` takes a members map; a nil map gives today's bytes, and it refuses members named `folders` or `settings`.
A beam file refuses a member named `lym.generated`; the hub file does not, since it carries no mark.
Regeneration builds every file before its first write. The hub write still comes first, then the beam writes, as before.
Hook rows in `TestRegenerateHubWorkspace` install the hook process-wide and are sequential, as the namer rows are; the no-hook row is parallel because it only reads.

## Batch 09-beam-start-workspace-task, attempt 1

Card 9 is committed as 205061a7e; the card gate (tier0) and the batch gate (tier0, tier1, guard tier0) pass.
The batch gate's test-only-code guard passed with the InstallWorkspaceContent allowlist entry removed; main now reaches it.
vscode.WorkspaceTasks returns (name, value) and panics if encoding fails; the value holds only fixed keys, so that cannot happen.
assertBeamStartTask and readWorkspaceTasks sit in internal/ideengine: the first in workspace_test.go, the second in spawn_hub_integration_test.go.
The two ide hub checks install the hook with t.Cleanup, so in a scenario it stays installed until the scenario's test ends, not the check's.
Later checks in that scenario therefore regenerate workspace files with a tasks key.
The task's presentation mirrors reed attach; VS Code running the process task from a workspace file is unrun.
The cold lint-comments fixer rewrapped comments in internal/ideengine/workspace.go and workspace_test.go during the card gate.
