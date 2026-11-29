```yaml
lens: code-tests
outcome: reported
```

Task: map each behaviour the diff adds or changes to the test row that would fail if it broke.

## Behaviour → pinning test

| Behaviour | Pinned by |
|---|---|
| `board-data.js` shape, escaping, render time, owner, types, areas, sections, projects and parents | `TestRenderBoardData/RenderWritesTheProjectionOfTheBoard` |
| Entry handle, project, section, waits_on, owner, recipe, revision, files, body, dates | same |
| Entry title, brief, kind; project title, brief, labels | **none** (F1) |
| Missing decision record not named; revision over stored entry | `RenderToDiskNamesNoMissingDecisionRecord` |
| `View` saves nothing; migrated revision; `BoardRevision` | the `BoardViewLeavesBoardJSON…` and `BoardRevision…` rows |
| `Outputs.Labels`; manifest; replay claims | `TestOutputs`, `TestRenderToDiskManifestCleanup`, `TestFabricReplay_Ledger` |
| Revision check: current, older, removed, existing, new, migrated | `TestExpectingRevision` |
| `board.html` bytes, script tag, no remote URL | `TestViewerPage` |
| Host, token, content type, foreign Origin, body cap, headers | `refusalsChangeNothing`, `assertHeaders` |
| Same-origin write accepted | **none** (F2) |
| CSP inline hashes, no `unsafe-inline` | `pageServesTheEmbeddedPage` |
| `connect-src 'self'` and the other CSP directives | **none** (F10) |
| `GET /api/board`, long-poll bound and drain | `boardMatchesView`, `unchangedAtBound`, `drainAnswersAtOnce` |
| Six ops match the CLI; refusal rules; unknown op, field, key | `opsMatchTheCLIVerbs`, `refusedWritesChangeNothing` |
| Stale edit, create, release | the conflict rows |
| Stale promote | **none** (F3) |
| File route: listed design file, unlisted name | `fileRoute` |
| File route: decision file, project design file | **none** (F8) |
| Lock, `ErrRunning`, state, log, launcher, `Register`, `Live`, idle, replaced, write in flight, drain | `TestRun` rows; Windows DACL by `TestHardenFileGrantsOnlyTheOwner` |
| Watch event wake; timer fallback | `changeWakesWaitingPollThroughWatch`, `…ThroughTimer` |
| Timer floor, doubling, ceiling, reset | **none** (F4) |
| `runOpen` paths and opener cap (injected) | `TestRunOpen` |
| `openerCap` role selection | **none** (F5) |
| Opener exit status from the real process | **none** (F7) |
| `--board-path` and run-agent refusals | `TestServeOpenRefusals` |
| Orch strand proceeds; server board has an empty strand name | **none** (F6) |
| Prime cwd, reuse, `running: true`, opener argument | `TestBoardServeScenario` |
| `RoleBoardServer` ended by `EndSubject` | `TestEndSubject_…` |
| Worktree tasks and keys | `TestWriteVSCodeConfig…`, `TestKeybindingsBlock`, `TestSeedKeybindings`, ide checks |
| Workspace seam: no hook, refusals, nothing written, hook arguments, splice | `TestRegenerateHubWorkspace` rows, `TestBuildWorkspace` |
| Beam with unreadable anchor still written | **none** (F9) |
| `beam start` task; hook installed in main | `TestWorkspaceTasks`, `TestWorkspaceContent`, ide checks, `TestPersistentPreRunE_InstallsSeams` |
| Page's in-browser behaviour | review check, exempt |

## Findings

**F1 — MEDIUM, design.** `internal/boardengine/view_test.go:94-225`.
No test asserts the projection's entry `title`, `brief` or `kind`, or a project's `title`, `brief` or `labels`. The fixture sets no brief at all, so dropping brief from `viewEntry` or `viewProject` passes. The server tests compare against `Board.View` itself. D1 lists these fields.
Evidence: `view_test.go:43-67` (fixture), `:129-214` (assertions).

**F2 — MEDIUM, design.** `internal/boardserve/server_test.go`, `refusalsChangeNothing`.
No row sends a write with the server's own `Origin`; only `http://evil.example` is sent. A wrongly built `origin` would answer 403 to every browser write, since browsers send `Origin` on POST, and all tests would pass.
Evidence: `write.go:60` (the check); `jsonWrite()` sets no `Origin`.

**F3 — MEDIUM, design.** `internal/boardserve/server_test.go`.
No test sends a promote with an older revision. Promote has no view pre-check, so replacing `s.board.Expecting(...).PromoteTo` with `s.board.PromoteTo` passes every test while D8's stale refusal is lost for promote.
Evidence: `write.go:211`; the conflict rows cover edit, create and release only.

**F4 — MEDIUM, design.** `internal/boardserve/run_test.go`, `fakeClock.After`.
The fake discards the wait duration, so nothing pins the one-second floor, the doubling to eight seconds, or the reset on a change (D11, `PATTERN-daemon-wakeups`). A zero or constant wait passes.
Evidence: `func (c *fakeClock) After(time.Duration)`; `run.go:171-199`.

**F5 — MEDIUM, design.** `internal/boardcli/open.go`, `openerCap`.
Nothing tests that a strand-named caller gets the keep-warm cap and the operator gets none. `TestRunOpen` injects `OpenerCap` directly, and the tier1 scenario runs with an empty strand and a stub that exits at once. Returning 0 always passes (D5).
Evidence: `open_test.go`, `NonZeroOpenerCap…` row; `serve_linux_integration_test.go` env.

**F6 — MEDIUM, design.** `internal/boardcli/serve.go`, `serveVerb`; `open.go`, `refuseRunAgent`.
Two D12 behaviours have no test:
- An orch strand name proceeds. `TestServeOpenRefusals` has only empty and run-agent names, so refusing every non-empty name passes.
- The server's board carries an empty strand name. The scenario sets `LYM_STRAND_NAME=`, so removing `serverConfig.StrandName = ""` passes.

Evidence: `serveopen_test.go` table; `serve_linux_integration_test.go` env.

**F7 — LOW, design.** `internal/boardcli/open.go`, `launchOpener`.
The opener-failure rows use fake channels, and the scenario's stub exits 0. A `launchOpener` that sends nil whatever `cmd.Wait` returns passes. The recorded `cmd.Wait` departure from `proc.Reap` exists to keep that status.
Evidence: `open_test.go`, `OpenerFailure…` row.

**F8 — LOW, design.** `internal/boardserve/server_test.go`, `fileRoute`.
Only an entry's design file is served in a test. Dropping `DecisionFile` or the project design files from `listedFiles` passes, though D10 names both file kinds.
Evidence: `server.go:294-308`.

**F9 — LOW, design.** `internal/fabricengine/hubworkspace.go`, `beamWorkspaceMembers`.
The branch where a beam's anchor cannot be read (Warn, file written without members, card 8) has no row in `TestRegenerateHubWorkspace`.
Evidence: the three rows added in `hubworkspace_integration_test.go`.

**F10 — LOW, design.** `internal/boardserve/server_test.go`, `pageServesTheEmbeddedPage`.
Only `script-src`, `style-src` and the absence of `unsafe-inline` are asserted. `connect-src *`, or a dropped `default-src 'none'`, passes, though D9 requires that the page connect only to its own origin.
Evidence: `server.go`, `contentSecurityPolicy`.

**F11 — LOW, consistency (test economy).** `internal/boardserve/server_test.go`, `apiRequestRecordsItsTime`.
It tests the unexported `lastAPIRequest` helper. `TestRun/IdleBoundCountsFromTheLastAPIRequest` already covers that behaviour through the public surface.
Evidence: `run_test.go`, `idleBoundCountsFromTheLastAPIRequest`.

## Tool calls
1. `cat internal/boardserve/server_test.go`: the manifest held no boardserve tests.
2. `cat run_test.go owneronly_windows_test.go`: lifecycle tests not in context.
3. `cat` of the boardengine view, expected and viewer tests, plus the diffs of the render, replay, config and runproc tests: not in context.
4. Diff of the fabric, vscode and ide tests: not in context.
5. Read of call 3's persisted output: it was truncated to a preview.
