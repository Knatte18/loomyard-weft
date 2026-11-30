## Batch 01-board-view-projection, attempt 1

The viewer page was never run: there is no JavaScript runtime on this machine (no node), so review must read internal/boardengine/board.html.
What the page assumes of the server:
- the token arrives in the URL fragment as `#<token>`; a leading `t=` is stripped;
- the page has an inline <script> and <style> and sets innerHTML for bodies, so the CSP must allow the inline script and style;
- every answer, refusals included, is JSON with a boolean `ok`; anything else is retried as a failed request;
- a write refusal is read as stale only when the answer HAS an `entry` key (`null` for a removed entry), so other refusals must omit it;
- `fields` keys are kind (create only), title, labels (array), brief, body, project (slug, "" for the root), depends_on (array of slugs, tasks only);
  edit sends only the fields the operator changed, create sends `slug` at top level and no `revision`.
The view carries only unmet dependencies, so the page's edit form prefills depends_on with those; a changed list drops the already met ones.
boardengine.StaleEntryError.Fresh is nil for a removed entry and also for a project, so nil alone does not mean removed.
boardengine.EntryRevision returns (string, error).
Gate calls here leave comment-lint fixes made by a cold fixer in the tree; re-read changed files before editing them.

Reads:
- `internal/boardengine/view.go`: BoardView, ViewProject, ViewEntry and their JSON keys, EntryRevision, BoardRevision, Board.View, buildView
- `internal/boardengine/expected.go`: Board.Expecting, StaleEntryError and the check run under the write lock
- `internal/boardengine/board.go` lines 17-215: Board, New, boardCriticalSection, migrateLoaded, UpsertTask, SetStatus
- `internal/boardengine/board.html`: the viewer page, its route constants, request and write bodies
- `internal/boardengine/project_test.go` lines 19-45: newProjectBoard and seedBoardJSON test helpers

## Batch 04-board-server-routes, attempt 1

For the verbs that run the server (internal/boardserve):
- Run(ctx, Options) returns ErrRunning when the lock is held. Options.Watch is
  func(dir string, names ...string) (<-chan fswatch.Event, func() error, error), so production wraps fswatch.Watch
  (return w.Events(), w.Close). Register is func() error. All of Paths, Board, BoardPath, LockWait (5s),
  IdleBound (30m), PollBound (50s), Log, Register, Replaced, Watch, Now and After must be set; none has a default,
  and the package declares no constants for the production values.
- Run truncates Paths.Log itself and then writes its pid line to Options.Log, so whoever redirects stderr to the
  log must open it with O_APPEND. Run creates Paths.Dir (0700); an opener creating the log first must create it too.
- Client side: Paths(fabricengine.HubScratchDir(hub)), Live, ReadState, Probe(ctx, port, token),
  PageAddress(port), WriteLauncher(paths, port, token).
One departure from card 4's wording: create has no view pre-check for an existing slug, because the
"already exists" StaleEntryError cannot be built outside boardengine; the write section refuses it with the same
409 and fresh entry. A removed entry on release/draft/undraft gets its wording from a write expecting a revision
no entry has, which writes nothing.
A cmd/lym guard refuses json Decoder.DisallowUnknownFields; write.go checks the request's keys itself. The guard
is not in card 4's gate, so it failed only at card 5's, and the fix is its own "(fix)" commit.
The Windows files were only vetted with GOOS=windows, never run. The viewer page has still never run in a browser.

Reads:
- `internal/boardserve/run.go`: Options, ErrRunning, Run and the watch loop
- `internal/boardserve/statefile.go`: StatePaths, Paths, State, ReadState, Live, PageAddress, WriteLauncher, Probe
- `internal/boardengine/expected.go`: Board.Expecting, StaleEntryError and the check run under the write lock
- `internal/boardcli/cli.go` lines 180-240: the promote verb; the upsert and set-status RunE bodies are at 585-680 and 752-797

## Batch 06-board-serve-open-verbs, attempt 1

Cards 6 and 7 are committed and the batch gate passed. The card gate runs tier0 only; TestBoardServeScenario (boardcli) and the whole
tier1 of internal/ideengine were also run by hand and passed. cmd/lym's guards were not run. The Windows opener was only vetted with GOOS=windows.
Departure (trailer on card 6): TestBoardServeScenario has no second `board serve` run beside a live server, since it would wait out the
production 5s lock wait (PATTERN-test-speed); tier0 TestWriteServeExit pins the `"running":true` envelope instead.
Additions the cards do not list: boardcli's open.go helpers refuseWithoutHub, writeServeExit, awaitServer and awaitOpener, TestWriteServeExit,
vscode's runTaskCommand constant and the test helper assertWorktreeTaskShapes. TestWriteConfigFallsBackToBareName and
TestWriteConfigLeavesUndecodableSettingsAlone were also edited, since both expected one task.
A `_linux_integration_test.go` name is no build constraint to go, so serve_linux_integration_test.go carries `//go:build linux`.
For the workspace-task card: `beamStartTaskLabel` ("beam start") is declared in internal/vscode/config.go and alt+shift+0 already runs it.

Reads:
- `internal/vscode/config.go`: WriteConfig, the task label constants and writeWorktreeTasks
- `internal/vscode/keybindings.go` lines 22-45: the key block's command constants and entries
- `internal/boardcli/cli.go`: Command, with the serve and open verbs and the PersistentPreRunE that fills location and config
- `internal/boardcli/open.go`: refuseRunAgent, openDeps, runOpen and spawnServer
- `internal/ideengine/spawn_clean_integration_test.go`: readTasks and assertWorktreeTasks

## Batch 08-workspace-content-seam, attempt 1

Cards 8 and 9 are committed; the batch gate (tier0) passed, and tier1 of internal/fabricengine and internal/ideengine
was also run through the gate and passed. cmd/lym's whole package was not run beyond what card 9's gate covers.
vscode.BuildWorkspace now takes a members map. When the spliced settings end in a line comment, it writes the first
member's comma on a new line, so the comment does not swallow it.
Gate calls leave comment-lint fixes made by a cold fixer in the tree.

Reads:
- `internal/fabricengine/hubworkspace.go`: WorkspaceContent, InstallWorkspaceContent, workspaceMembers and regenerateHubWorkspace (build all files, then write)
- `internal/ideengine/workspacecontent.go`: the installed hook writing the beam start task
- `internal/vscode/config.go` lines 170-260: task labels, WorkspaceTasks and writeWorktreeTasks
