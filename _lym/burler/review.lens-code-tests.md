```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens, mapping each behaviour the diff adds or changes to the test row that would fail if it broke.

**Behaviour → pinning test**

boardengine
- board-data.js shape, placement, fields, HTML escaping, type/area split, revisions → `TestRenderBoardData`
- `waits_on` falling back to a slug; untyped note in the Other section → none (F10)
- Missing decision record, `BoardRevision`, `View` migrating without writing → `TestRenderBoardData`
- `Expecting`: saved, stale, removed, existing, new, migrated → `TestExpectingRevision`
- board.html verbatim, loads board-data.js, no remote URL → `TestViewerPage`
- Manifest lists both files → `TestRenderToDiskManifestCleanup`; replay claims → `TestFabricReplay_Ledger`; `Outputs.Labels` → `TestOutputs`

boardserve handler
- Host, token, content type, foreign Origin, body cap, headers → `TestServer/TransportRefusalsChangeNothing`
- The server's own Origin accepted → none (F1)
- 405 and 404 for a wrong method or unknown route → none (F9)
- CSP → `TestServer/Page`; CRLF normalisation before hashing → none (F9)
- Board, long poll (bound, change, drain) → `TestServer/Board`, `/LongPoll`
- File route, design file and unlisted name → `TestServer/Files`; decision record and project design file → none (F8)
- Six ops, run lock, listed refusals, stale edit/release → `OpsWriteAsTheCLIDoes`, `WriteRefusalsChangeNothing`
- Stale promote refused; draft/undraft/release re-checked in the write section → none (F2)
- Project refused by release/draft/undraft; field on a field-less op → none (F7)

boardserve lifecycle
- Held lock, leftover state and log, register, state, perms, launcher, `Live` → `TestRun`
- Lock wait outlasting a momentary holder → none (F4)
- Idle, postponed idle, replaced, in-flight write, waiting poll at exit, event wake, timer fallback → `TestRun`
- Timer back-off from 1s to 8s and its reset → none (F3)
- `Probe` failing on a non-200 answer → none (F5)
- Windows DACL → `TestHardenFileGrantsOnlyTheOwner`

CLI
- `runOpen` paths, cap, no cap, opener failure → `TestRunOpen`
- Run-agent and `--board-path` refusals → `TestServeOpenRefusals`; an orch strand proceeding → none (F6)
- Spawn in the prime, token-free address, opener argument, second open, second serve → `TestBoardServeScenario`
- `serve` registering `board-server` under `HubOwner`; `open` setting `OpenerCap` from the strand; server stderr reaching server.log → none (F6)
- Role ended at takeover → `TestEndSubject_...`

VS Code, ide, fabric
- Worktree tasks, keys, second seed → vscode tests and the ide `assertWorktreeTasks` checks
- Workspace members, reserved names → `TestBuildWorkspace`, `TestRegenerateHubWorkspace`
- Unreadable beam anchor builds the file without members → none (F10)
- `WorkspaceTasks`, `WorkspaceContent`, hook install, hub and beam files → their tests, `TestPersistentPreRunE_InstallsSeams`, the ide hub checks
- Daemon-wakeups list → `daemonwakeups_test.go`
- The viewer's in-browser behaviour is a review check by the plan, so it is not listed.

**Findings**

- **F1. MEDIUM, consistency.** `internal/boardserve/server_test.go` (the `serve` helper and the `ForeignOrigin` row), evidence `internal/boardserve/write.go` `serveWrite`: no request ever carries the server's own `Origin`. A browser sends it on every page POST, so a wrong comparison would refuse every page write while all tests pass. Add a row with `Origin: http://127.0.0.1:4242` that is saved.
- **F2. MEDIUM, consistency.** `server_test.go` `WriteRefusalsChangeNothing`, evidence `write.go` `applyWrite`: there is no stale-promote row. If promote ran on `s.config.Board` instead of the `Expecting` copy, a stale promote would be written and nothing would fail. The same holds for the write-section re-check of release, draft and undraft, which the view pre-check hides.
- **F3. MEDIUM, consistency.** `internal/boardserve/run_test.go` `fakeClock.After`, evidence `run.go` `watchBoard`: the fake discards the duration, so the 1s base, doubling, 8s ceiling and reset (D11, `PATTERN-daemon-wakeups`) are unpinned. A constant or sub-second computed interval passes, and the literal scan does not see computed ones.
- **F4. LOW, consistency.** `run_test.go` `HeldLockWritesNothing`, evidence `run.go` `Run`: the lock is held for the whole call. Replacing `AcquireWriteLockWithin` with a non-blocking try passes, although D11 requires the wait so `open`'s liveness read never turns the server away.
- **F5. LOW, consistency.** `internal/boardserve/state.go` `Probe`: only its success is tested (`run_test.go`, the tier1 scenario), and `open_test.go` fakes it. A `Probe` that ignored the status would let `open` accept a server that rejects the token. Add a wrong-token assertion.
- **F6. MEDIUM, consistency.** `internal/boardcli/cli.go` `openCmd`/`serveCmd` wiring:
  - No test reads the `runproc` record that `serve` registers (`RoleBoardServer` under `HubOwner`). `TestRun` uses a fake `Register`, so a wrong owner or role would leave a takeover not ending the server.
  - No test covers `OpenerCap` coming from `KeepWarm` only when a strand name is set. `TestRunOpen` injects the cap.
  - No test reads server.log after a real spawn (`spawnServer` stderr plus `Log: cmd.ErrOrStderr()`), which the refusals point to for the pid.
  - D12's "an orch's strand name proceeds" has no row in `serveopen_test.go`.
- **F7. LOW, consistency.** `server_test.go`, evidence `write.go`: the `isProject` branch of release/draft/undraft and the "takes no field" branch have no row. The fixture holds no project. Without the `isProject` case, a project slug would be answered as a removed entry.
- **F8. LOW, consistency.** `server_test.go` `Files`, evidence `server.go` `serveFile`: only an entry's design file is served in a test. Dropping `entry.DecisionFile` or `project.DesignFile` from the listed names passes, and the page links both.
- **F9. LOW, consistency.** `server.go`: the `allow` 405 refusals, the unknown-path 404s and `contentSecurityPolicy`'s CRLF-to-LF step have no row. Without the CRLF step, a CRLF checkout of board.html would serve hashes the browser rejects.
- **F10. LOW, consistency.** `internal/boardengine/view_test.go` and `internal/fabricengine/hubworkspace_integration_test.go`: no row covers an untyped note in the Other section, a `waits_on` dependency the board does not hold (named by slug), or a beam whose anchor cannot be read (file written without members, `hubworkspace.go` `regenerateHubWorkspace`).

Seen outside this lens: `cli.go` passes `PollBound: 30 * time.Second`, while card 4 states a production bound of 50 seconds.

Tool calls: none.
