```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens, mapping each behaviour the diff adds or changes to the test row that would fail if it broke.

## Behaviour → pinning test

**Projection and render (card 1)**
- `board-data.js` wrapper and HTML escaping → `TestRenderBoardData/Projection`
- Section, project and waits_on placement; project parents → same
- Ready, Running, layer, Draft, typed-note and Done sections → same
- Independent section and "Other" notes section → **none** (F12)
- Types/areas split, owner, dates, recipe, design and decision names → same
- Entry and project title and brief, project labels → **none** (F12)
- Revision taken over the stored entry; `BoardRevision` → `Projection`, `MissingRecordKeepsStoredRevision`, `BoardRevision`
- `View` migrates without saving → `ViewMigratesWithoutSaving`
- `View` drops the decision file of a missing record → **none** (F12)
- `Outputs.Labels` → `TestOutputs`
- Manifest lists both files → `TestRenderToDiskManifestCleanup`

**Revision check (card 2)**
- Save, migrated entry, create, and the changed, status-only, removed and exists refusals → `TestExpectingRevision`

**Page and replay (card 3)**
- Embedded bytes, `board-data.js` script tag, no external URL → `TestViewerPage`
- Replay claims → `TestFabricReplay_Ledger`
- In-browser behaviour → review check, no JS runtime

**Server (card 4)**
- Host, token, content type, origin, body cap, unknown key and route → `testTransportRefusals`
- Response headers, page bytes, CSP hashes, route paths → `serve`, `testPageAndPolicy`
- CSP CRLF normalisation → **none** (F7)
- Board GET; design-file serve and 404 → `testReadRoutes`
- Decision-file and project design-file serve → **none** (F6)
- Six ops → `testOps`
- body, project and depends_on fields → **none** (F9)
- Stale edit, release, removed release, existing create → `testRefusedWrites`
- Stale promote → **none** (F4)
- Status, note and task refusals, run lock, unknown op and field → `testRefusedWrites`
- Project refusal; fields on a field-less op → **none** (F10)
- Long-poll bound, change, drain → `testLongPoll`

**Lifecycle (card 5)**
- `Live`, `ErrRunning`, state, log first line, register, mode, launcher → `TestRun`
- `Probe` rejects a non-200 → **none** (F5)
- Idle exit, replaced exit, drain finishes a write → `TestRun`
- No new request taken during the drain → **none** (F11)
- Event wake, timer-only wake → `TestRun`
- Timer 1 s doubling to 8 s and reset → **none** (F2)
- Windows DACL → `TestHardenFileGrantsOnlyTheOwner`

**Verbs (card 6)**
- Live, mid-wait, no state, dead pid, spawn, prime/spawn/opener failure, capped and uncapped → `TestRunOpen`
- A running pid whose state fails `Probe` is not taken → **none** (F1)
- Run-agent and `--board-path` refusals → `TestServeOpenRefusals`
- Orch strand proceeds → **none** (F8)
- Strand name sets the keep-warm cap → **none** (F3)
- `serve` registers under `HubOwner`/`RoleBoardServer` → **none** (F3)
- Server stderr goes to the server log; envelope `launcher` → **none** (F3)
- Prime cwd, second open, second serve → `TestBoardServeScenario`
- `RoleBoardServer` is ended → `TestEndSubject_...`

**Cards 7–9**
- Worktree tasks, keys, `WorkspaceTasks`, `ideengine.WorkspaceContent`, hook install, ide hub checks → the named vscode, ide and `cmd/lym` tests
- `BuildWorkspace` members and refusals → `TestBuildWorkspace`
- No hook, hook arguments, refusal writes nothing → `TestRegenerateHubWorkspace`
- Unreadable beam anchor builds without members → **none** (F13)

## Findings

**F1. MEDIUM, consistency** — `internal/boardcli/open.go:98`; `open_test.go`.
Deleting `deps.Probe(recorded) == nil` fails no `TestRunOpen` row: every row where the pid runs and the lock is held records token `live`, and `FreeLockSpawns` overwrites the `old` state before the wait. D5's "answers a request carrying its token" is unpinned. Add a held-lock, running-pid, non-answering-token row to `NoServerAnswers`.

**F2. MEDIUM, consistency** — `internal/boardserve/run.go:177-207`; `run_test.go` `fakeClock.After`.
`After` ignores its duration argument. A watch loop with no doubling, no 8 s ceiling, no reset on change or a 1 ms timer passes `TestRun`, so D11's timer schedule and the daemon-wakeups floor and backoff are unpinned. Record the durations and assert them.

**F3. MEDIUM, consistency** — `internal/boardcli/cli.go`, `serveCmd` and `openCmd` RunE; `spawnServer` in `open.go`.
The verb wiring has no row:
- `deps.OpenerCap = KeepWarm(...).Cap` when a strand name is set, zero otherwise. `TestRunOpen` sets `OpenerCap` by hand, and the tier1 scenario runs with an empty strand.
- `serve`'s `Register` owner and role.
- The spawned server's stderr reaching `server.log`, which the timeout refusal relies on to name the pid.
- The envelope's `launcher` key.

The last three can be assertions in `TestBoardServeScenario`.

**F4. MEDIUM, consistency** — `internal/boardserve/write.go:131`; `server_test.go` `testRefusedWrites`.
No stale-promote row. Replacing `expecting.PromoteTo` with `s.config.Board.PromoteTo` passes every test, and a stale promote would then write. `testOps` sends only current revisions. The write-section re-check on release, draft and undraft (`write.go:162`) is also unpinned, since the stale release rows stop at the view check.

**F5. LOW, consistency** — `internal/boardserve/lifecycle.go:140`.
`Probe` is only asserted to succeed (`testRunStartState`), and `TestRunOpen` fakes it. A `Probe` that ignores the status code passes. Add a wrong-token assertion.

**F6. LOW, consistency** — `internal/boardserve/server.go:262-269`.
Only an entry's design file is fetched. Dropping `listed[entry.DecisionFile]` or `listed[project.DesignFile]` fails nothing, although D10 serves both kinds and the page links them.

**F7. LOW, consistency** — `internal/boardserve/server.go:101`.
The CRLF normalisation in `contentSecurityPolicy` has no row: `testPageAndPolicy` uses the LF page, so removing the line passes.

**F8. LOW, consistency** — `internal/boardcli/serveopen_test.go`.
The D12 acceptance criterion "with an orch's strand name or none they proceed" has only the empty-name row. A `refuseRunAgent` that refused every non-empty strand would pass. Add an orch row expecting the `--board-path` refusal.

**F9. LOW, consistency** — `internal/boardserve/write.go:57-60`.
No test sends `body`, `project` or `depends_on` in a create or edit, nor `brief` in a create. Removing any of those from `opFields` passes, while the page sends them.

**F10. LOW, consistency** — `internal/boardserve/write.go:89-90`, `178-179`.
Two refusal branches have no row: release, draft or undraft of a project, and a field sent to an op that takes none. The fixture holds no project.

**F11. LOW, consistency** — `internal/boardserve/run.go:146-148`; `testRunDrainFinishesWrites`.
Nothing asserts that a new request fails once `Live` reads false. Removing the listener close before the release passes, because `Shutdown` still closes it later. D11's "stops taking new requests, then releases its lock" is unpinned.

**F12. LOW, consistency** — `internal/boardengine/view.go` (`viewSections`, `sectionName`, `viewEntry`, `viewProjects`, `Board.View`).
Projection behaviour with no row:
- the Independent and "Other" sections, which the fixture never produces;
- entry and project `title` and `brief`, and project `labels` (the server tests compare `View` with itself);
- `Board.View` clearing the decision file of a missing record, which is tested only through `RenderToDisk`.

**F13. LOW, consistency** — `internal/fabricengine/hubworkspace.go`, the `NamedWorktree` failure branch in `regenerateHubWorkspace`.
No row covers a beam whose anchor cannot be read: the file should still be written, without hook members.

Outside my lens: `TestRunOpen/TheAddressHoldsNoToken` looks redundant with the exact-address assertion in `LiveServer`.

Tool calls: none; the inherited context covered everything the procedure needed.
