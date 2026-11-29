```yaml
lens: code-tests
outcome: reported
```

Task: for each behaviour the diff adds or changes, find the test row that would fail if it broke (lens code-tests).

**Behaviour → pinning test** (static reading only; I ran no tests)

| Behaviour | Pinned by |
|---|---|
| `board-data.js` assignment, HTML escaping, sections, placement, parents, types/areas, owner, recipe, dates, revision | `TestRenderBoardData/Projection` |
| `design_file` of entries and of a project | same |
| `decision_file` named when the record exists | **none** (F3) |
| entry `brief`, `body`; project `title`, `brief`, `labels` | **none** (F6) |
| revision taken over the stored entry in `RenderToDisk` | `…/MissingDecisionRecord` |
| revision taken over the stored entry in `Board.View` and `checkExpected` | **none** (F4) |
| `BoardRevision`; `View` migrates without saving | `…/BoardRevision`, `…/ViewMigratesWithoutSaving` |
| `Outputs.Labels` | `TestOutputs` |
| `Expecting`: saved, stale, removed, exists, migrated, nothing written | `TestExpectingRevision` |
| stale/exists refusal on a project slug gives nil `Fresh` | **none** (F8) |
| `board.html` bytes, script tag, no remote URL; manifest; replay claims | `TestViewerPage`, `TestRenderToDiskManifestCleanup`, `TestFabricReplay_Ledger` |
| in-page JavaScript | review check (no JS runtime) |
| Host, token, content type, Origin, body cap, unknown key, headers, CSP | `TestServer/TransportRefusals`, `serve`, `Page` |
| `GET /api/board`; long poll on bound, change, drain | `TestServer/Board`, `LongPoll` |
| `after` already stale answers at once | **none** (F9) |
| file route serves an entry's design file, 404 otherwise | `TestServer/File` |
| file route serves a decision file or a project's design file | **none** (F3) |
| six ops succeed; op refusals; stale edit, release, create | `TestServer/Writes`, `Refusals`, `Stale` |
| stale promote refused | **none** (F1) |
| lock held, state, log, token, modes, launcher, `Live` | `TestRun/LockHeld`, `Serves`, `NoStateDirectory` |
| idle, replaced and drain exits; event, timer and wake pace | `TestRun` rows |
| only `/api` requests postpone the idle exit | **none** (F7) |
| Windows DACL | `TestHardenFileGrantsOnlyTheOwner` |
| `runOpen` paths, refusals, cap and no-cap waits | `TestRunOpen` |
| strand name picks the keep-warm cap, no strand means no cap | **none** (F5) |
| server registers in `runproc` as `RoleBoardServer` under `HubOwner` | **none** (F2) |
| `EndSubject` ends that role | `TestEndSubject_…` |
| run-agent and `--board-path` refusals | `TestServeOpenRefusals` |
| spawn in the prime, envelopes, second serve | `TestBoardServeScenario` |
| worktree tasks, keys, workspace task, member splice and refusals, hook install, wake list | `vscode` tests, ide checks, `TestWorkspaceContent`, `TestRegenerateHubWorkspace`, `TestPersistentPreRunE_InstallsSeams`, daemon-wakeups guard |
| unreadable beam anchor: file still written, no members | **none** (F10) |

**Findings** (all class `design`)

- **F1, MEDIUM.** `internal/boardserve/write.go:122`: no row sends a stale `promote`. Dropping `Expecting` there would let a page promote an entry changed since it was read, and every test would still pass. `TestServer/Stale` (`server_test.go:398-417`) has Edit, Release, removed Release and Create only. Add a promote row.
- **F2, MEDIUM.** `internal/boardcli/serve.go:51-53`: the production `Register` closure is untested. `TestRun` fakes `Register`, `TestEndSubject` hand-writes the record, and `TestBoardServeScenario` (`serve_linux_integration_test.go:67-103`) never reads the run-process directory. A removed or wrong-owner registration, which a hub takeover depends on, passes. Assert the record in the scenario.
- **F3, MEDIUM.** `internal/boardserve/server.go:277-283` and `internal/boardengine/view.go` (`entry.DecisionFile = …`): no test shows a `decision_file` for an entry whose record exists, or serves a decision file or a project's design file. `view_test.go:222` asserts only the empty case, and `server_test.go:438-453` serves only `design-draft.md`. Dropping any of the three passes.
- **F4, LOW.** `internal/boardengine/board.go` (`View`) and `expected.go` (`checkExpected`): nothing fails if either passes the record-stripped copy as `stored`. Every edit of a discussed entry with a missing record would then be refused as stale, or its `Fresh` revision would be unusable. `MissingDecisionRecord` goes through `RenderToDisk` only. Add a row that runs `View` and then an `Expecting` edit on such an entry.
- **F5, LOW.** `internal/boardcli/open.go:83-89` (`productionOpenDeps`): no test fails if the `strand != ""` condition is inverted or the cap is never set. `TestRunOpen` injects `OpenerCap`, and the scenario's opener stub exits at once.
- **F6, LOW.** `internal/boardengine/view.go` (`buildView`): no literal assertion on an entry's `brief` or `body`, or on a project's `title`, `brief` or `labels`. `view_test.go:164-198` omits them, and `TestServer/Board` compares `View` with `View`. The page renders and edits these fields.
- **F7, LOW.** `internal/boardserve/server.go:104-109`: no row shows that `GET /` or `/file/` leaves the idle clock alone. `ARequestPostponesTheIdleExit` (`run_test.go:408-420`) uses `/api/board` only.
- **F8, LOW.** `internal/boardengine/expected.go` (`checkExpected`): the documented nil `Fresh` for a project slug has no row in `TestExpectingRevision` or `TestServer/Stale`, for example a page create of the slug `group`.
- **F9, LOW.** `internal/boardserve/server.go:202-222`: every long-poll row sends the current revision (`server_test.go:491`, `run_test.go:220`). A page whose `after` is already stale has no row requiring an immediate answer.
- **F10, LOW.** `internal/fabricengine/hubworkspace.go` (the `NamedWorktree` failure branch in `regenerateHubWorkspace`): the Warn-and-build-without-members path has no row in `TestRegenerateHubWorkspace`.

Tool calls: none; the inherited context covered everything the lens needed.
