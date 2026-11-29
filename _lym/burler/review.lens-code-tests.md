```yaml
lens: code-tests
outcome: reported
```

Task: for each behaviour the diff adds or changes, name the test row that fails if it breaks.

**Behaviour → pinning test**

Projection, revision, render (boardengine)
- `board-data.js` wrapper and HTML escaping: `TestRenderBoardData/ScriptEscapesHTML`, `decodeBoardData`
- header, projects, entry placement, labels split, recipe, status, dates, files, revision: `TestRenderBoardData` `Header`, `Projects`, `Entries`
- decision file omitted when its record is missing, revision over the stored entry: `/RenderToDiskOmitsMissingDecisionFile`
- `BoardRevision`, `View` migrating without saving: `/BoardRevision`, `/BoardViewMigratesWithoutSaving`
- `waits_on` slug fallback, project labels, a non-prime effective owner: none (F7)
- `Outputs.Labels`: `TestOutputs`
- `board.html` verbatim, script tag, no external URL: `TestViewerPage`
- manifest and disk files: `TestRenderToDiskManifestCleanup`
- replay claims: `TestFabricReplay_Ledger`
- stale, removed and existing-slug refusals, nothing written: `TestExpectingRevision`
- in-browser page behaviour: review check by plan, no row expected

Server (boardserve)
- Host, token, content type, foreign Origin, body cap: `ChecksRefuseFailedRequests`
- the server's own Origin accepted: none (F1)
- no-store, nosniff, no CORS: `EveryAnswerCarriesTheHeaders`
- page bytes, script and style hashes, no `unsafe-inline`: `ServesThePage`
- the other CSP directives: none (F8)
- projection route: `ServesTheProjection`
- six ops match the CLI: `WritesMatchTheCLI`
- op rules, unknown op, stale edit, release and create, run lock: `RefusesWritesAndChangesNothing`, `EditOfARunningTaskMatchesTheCLI`
- stale promote: none (F3)
- field allowlist: `unknown field` (create only); edit and no-field ops: none (F4)
- 405 on a wrong method, 400 on a non-JSON body, unknown top-level key ignored: none (F9)
- long-poll bound, change and drain: `LongPollAnswersAsSpecified`
- design file of an entry served, unlisted name 404: `ServesListedFilesOnly`
- decision file and project design file served: none (F5)
- lock held, leftover state and log, pid line, token, modes, launcher: `ErrRunningWhenTheLockIsHeld`, `ReplacesLeftoverStateAndLog`
- idle bound, replaced binary, drain with a write in flight, poll answered on exit: the matching `TestRun` rows
- file watch and timer fallback wakes: `FileWatchWakesWaitingPoll`, `TimerWakesWaitingPollWhenWatchFails`
- watch timer 1 s, doubling to 8 s, reset on change: none (F2)
- Windows DACL: `TestHardenFileGrantsOnlyTheOwner`

Verbs (boardcli)
- spawn or reuse, pid not running, prime or spawn failure, log named, opener cap and no cap, no token in the address: `TestRunOpen`
- a state whose probe fails is not accepted: none (F1b below, filed as F6)
- run-agent and `--board-path` refusals: `TestServeOpenRefusals`
- orch strand proceeds: none (F10)
- built-binary open, reuse, second serve, prime cwd: `TestBoardServeScenario`
- serve's `runproc` registration: none (F11)
- keep-warm cap chosen only for a strand caller: none (F12)
- `RoleBoardServer` ended by `EndSubject`: `TestEndSubject_...`

VS Code and fabric
- two worktree tasks and presentation, bare `lym` fallback: `config_test.go` rows, `assertWorktreeTasks`
- keys, one of each after a second seed: `TestKeybindingsBlock`, `TestSeedKeybindings`
- member splice and refusals: `TestBuildWorkspace`
- hook arguments, mark/folders/settings refusal writes nothing, no hook: `TestRegenerateHubWorkspace`
- unreadable beam anchor writes the file with no members: none (F13)
- `beam start` member and hook: `TestWorkspaceTasks`, `TestWorkspaceContent`, `assertBeamStartTask`
- hook installed in root: `TestPersistentPreRunE_InstallsSeams`

**Findings** (all class `consistency`: coverage gaps)

- **F1, MEDIUM**, `internal/boardserve/server_test.go`: no test sends a write with the server's own `Origin`, so a wrong `origin()` would refuse every browser write and stay green. `post` (server_test.go:565-573) sets only `Content-Type`, as does `sendRequest` (run_test.go:553-561); the only `Origin` row is the foreign one (server_test.go:90-93). Evidence: write.go:72, server.go:184.
- **F2, MEDIUM**, `internal/boardserve/run_test.go`: the watch loop's one-second floor, doubling, eight-second ceiling and reset are unpinned, because `fakeClock.After` discards the duration (run_test.go:413). `delay` could be 0 or never back off with every row green. Evidence: run.go:205-227.
- **F3, MEDIUM**, `internal/boardserve/server_test.go`: no row sends a promote with an older revision, so dropping `Expecting` from `promote` fails nothing (rows at server_test.go:340, 261 cover only a task and a current revision). The in-write-section `Expecting` of release, draft, undraft and create (write.go:159, 205) is likewise unpinned, since the view check answers first. Evidence: write.go:173.
- **F4, MEDIUM**, `internal/boardserve/server_test.go`: the field allowlist is tested only for create (server_test.go:346). An edit carrying `status` or `kind`, or a release carrying any field, has no row, so widening `opFields[opEdit]` lets the page set a status and nothing fails. Evidence: write.go:44-47, 279-291.
- **F5, LOW**, `internal/boardserve/server_test.go:462-483`: only an entry's design file is served. A decision record and a project's design file, both of which D10 requires, have no row. Evidence: server.go:287-295.
- **F6, MEDIUM**, `internal/boardcli/open_test.go`: no `TestRunOpen` case has a failing `Probe` (the fixture and both overrides return nil, lines 36 and 174), so ignoring the probe result passes. D5 requires waiting until the state answers its token. The real `Probe`'s non-200 failure (state.go:151) has no row either. Evidence: open.go:147.
- **F7, LOW**, `internal/boardengine/view_test.go`: three projection rules have no distinguishing row. No fixture dependency lacks a handle (`waits_on` slug fallback, view.go:249-253); `Projects` never compares `labels` (view_test.go `Projects` subtest); every entry's owner equals the prime owner, so using `primeOwner` in place of `ownerOf` passes (view.go:212).
- **F8, LOW**, `internal/boardserve/server_test.go:158-174`: `default-src 'none'`, `connect-src 'self'`, `base-uri`, `form-action` and `frame-ancestors` are unasserted, though D9 requires the page to connect only to its own origin. Evidence: csp.go:33-35.
- **F9, LOW**, `internal/boardserve/server_test.go`: the 405 method refusal, the 400 non-JSON body and the acceptance of an unknown top-level key (the behaviour a `Pattern-Departure` commit chose) have no row. Evidence: server.go:301-307, write.go:87-91.
- **F10, LOW**, `internal/boardcli/serveopen_test.go`: D12's "with an orch's strand name ... they proceed" has no row; the table holds only an empty strand and a driver. Evidence: open.go:251-258.
- **F11, MEDIUM**, `internal/boardcli/serve.go:51-53`: nothing checks that `serve` registers under `runproc.HubOwner` with `RoleBoardServer`. `TestRun` fakes `Register`, the scenario test never reads the run-process record, and the `EndSubject` test writes its own record. A broken registration would leave the server alive through a hub takeover.
- **F12, LOW**, `internal/boardcli/open.go:198-200`: no test pins that `productionOpenDeps` sets `OpenerCap` for a strand caller and leaves it zero otherwise; `TestRunOpen` injects the cap. A real opener's non-zero exit reaching the channel through `startDetached` (open.go:233-241) is also only faked.
- **F13, LOW**, `internal/fabricengine/hubworkspace.go:282-289`: a beam whose anchor cannot be read, which should still write its file without hook members, has no row.

Tool calls (5):
1. Read `internal/boardserve/server_test.go`: test files were not in the manifest.
2. Read `internal/boardserve/run_test.go`: same.
3. Read `internal/boardcli/open_test.go`: same.
4. `cat view_test.go` and the `board_test.go` diff: same.
5. `cat` of `viewer_test.go`, `serveopen_test.go`, the Linux integration test, plus the diffs of the remaining test files: same.
