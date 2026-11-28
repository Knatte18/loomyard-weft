```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens, mapping each behaviour the diff adds or changes to the test row that would fail if it broke.

**Behaviour → pinning test**

Projection, revision, render, replay:
- `board-data.js` wrapper, placement, parents, sections, facts and type/area split → `TestRenderBoardData`
- HTML escaping → `BodyCannotEndTheScript`
- Stored-entry revision with a missing record → `MissingDecisionRecordIsNotNamed`
- `BoardRevision` → its subtest; `Board.View` migrates without saving → `ViewMigratesWithoutSaving`
- `Outputs.Labels` → `TestOutputs`
- `board.html` verbatim → `TestViewerPage`; both files written and in the manifest → `TestRenderToDiskManifestCleanup`
- Replay claims → `TestFabricReplay_Ledger`
- Sync and owner-set commit of both files → existing whole-tree sync and `Render` file names (no new row)
- Expected revision (current, older, migrated, removed, create existing or new) → `TestExpectingRevision`

Server handler:
- Host, token, Content-Type, foreign Origin, body cap, unknown key, unknown path → `TransportRefusalsChangeNothing`
- A write with the server's own `Origin` is accepted → **none** (F1)
- Response headers → `serve` helper
- CSP hashes, no `unsafe-inline` → `PageCarriesItsOwnPolicy`; CSP `default-src` and `connect-src` → **none** (F5)
- `/api/board` → `BoardIsTheProjection`; long poll → `LongPoll`
- File route: design file and unlisted names → `FileRouteServesOnlyListedFiles`; decision file and project design file → **none** (F4)
- Operations match the CLI writes → `OperationsWriteAsTheCLIDoes`; refusals → `RefusedWritesChangeNothing`
- Stale edit, release and create → `StaleWritesAnswerTheFreshEntry`; stale promote → **none** (F2)

Lifecycle:
- `ErrRunning` → `HeldLockIsErrRunningAndWritesNothing`
- State, token, log first line, launcher, mode 0600, `Probe` → `ServesOverALeftoverState`
- Leftover state removed before serving → **none** (F6)
- Backoff and no-watch fallback → `TimerBacksOff…`; watch event and floor → `WatchEventWakesAWaitingRequest`
- Idle and binary exits → `IdleExit`, `ARequestPutsTheIdleExitOff`, `ReplacedBinaryExit`
- Drain completes the write and answers waiters, lock released → `ExitAnswersWaiters…`
- No new request taken after the lock release → **none** (F7)
- Windows DACL → `TestHardenFileGrantsOnlyTheOwner`

Verbs:
- `runOpen` paths, cap and refusals → `TestRunOpen`
- `--board-path` and run-agent refusals → `TestServeOpenRefusals`
- Detached spawn in the prime, envelope, second serve, Linux opener → `TestBoardServeScenario`
- `runproc` role ended by `EndSubject` → `TestEndSubject_…`
- `serve` registers itself as `board-server` under `HubOwner` → **none** (F3)
- Opener cap chosen from the strand name → **none** (F8)

VS Code and seam:
- Worktree tasks → vscode config tests and `assertWorktreeTasks`; keys → `TestKeybindingsBlock`, `TestSeedKeybindings`
- Member splice and refusals → `TestBuildWorkspace`; `WorkspaceTasks` and the hook → `TestWorkspaceTasks`, `TestWorkspaceContent`
- Seam arguments, mark refusal, nothing written, no hook → `TestRegenerateHubWorkspace`
- Beam with an unreadable anchor gets a file with no extra member → **none** (F9)
- Hook installed → `TestPersistentPreRunE_InstallsSeams`; hub and beam `beam start` → ide hub checks
- Viewer JavaScript → review only, as the plan states

**Findings**

- **F1. MEDIUM, design.** `internal/boardserve/server.go:251` (the Origin check). No test sends a write with the server's own `Origin`. A browser sends it on every page POST, so a wrong origin string would refuse every page write while the suite stays green. `server_test.go` has only the `ForeignOrigin` row (about line 189), and its `serve` helper sets no `Origin`.
- **F2. MEDIUM, design.** `internal/boardserve/write.go:146` (`promote`). No stale-promote row exists. Dropping `.Expecting(...)` from promote passes every test, because the only promote row (`OperationsWriteAsTheCLIDoes`) uses the current revision, and the table in `StaleWritesAnswerTheFreshEntry` (`server_test.go`, about lines 378-381) holds edit, release and create only. D8 requires the stale refusal. Add a row to that table.
- **F3. MEDIUM, design.** `internal/boardcli/viewer.go:72-73`. Nothing pins that `serve` registers itself in `runproc` as `RoleBoardServer` under `HubOwner` (D11). `run_test.go` counts calls to a fake `Register`, `end_test.go` plants the record by hand, and `TestBoardServeScenario` never reads the record. Without the registration, a hub takeover would leave the server running. An assertion in the scenario would cover it.
- **F4. LOW, design.** `internal/boardserve/server.go:221-228`. The file route is tested only with an entry's design file. Dropping `DecisionFile` or the project `DesignFile` from the listed set passes, although D10 and the page link both.
- **F5. LOW, design.** `internal/boardserve/server.go:324-325`. The CSP's `default-src 'none'` and `connect-src 'self'` are not asserted (`server_test.go`, about lines 212-226). D9 requires that the page connect only to its own origin, and losing `connect-src` would also block every page fetch.
- **F6. LOW, design.** `internal/boardserve/run.go:95`. Deleting the leftover-state removal passes `ServesOverALeftoverState`, because `writeState` overwrites the file anyway. D5 relies on removal right after the lock is taken. Asserting inside the `Register` callback that no state file exists would pin it.
- **F7. LOW, design.** `internal/boardserve/run.go:140-143`. D11 says the exiting server stops taking requests before it releases the lock. `ExitAnswersWaiters…` checks that the lock is free while a write is blocked, but never that a new request is then refused.
- **F8. LOW, design.** `internal/boardcli/viewer.go:112-117`. The rule "a strand name takes the keep-warm cap, no strand name waits uncapped" has no test, since `TestRunOpen` injects `OpenerCap` directly (D5).
- **F9. LOW, design.** `internal/fabricengine/hubworkspace.go`, in `regenerateHubWorkspace`, the branch where `lymcwd.NamedWorktree` fails for a beam. Card 8's rule that the file is still written, with no hook members, has no row in `TestRegenerateHubWorkspace`.

F3 and F8 appear to fall under the `verb-wiring-behaviors-untested` carry-over in the decision record.

Tool calls: none; the inherited context held everything the procedure needed.
