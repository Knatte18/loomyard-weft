---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/planner.go:203
    summary: When every desktop from the start through the last one is full, Plan returns a warning and creates no next desktop, so a run window whose run desktop is the last one and full is left on the active desktop
    fix: "In `Plan` (internal/kwinplace/planner.go), replace the final `return Placement{Placed: placed.InternalID, Warning: ...}` with `return Placement{Placed: placed.InternalID, Create: missingDesktops(len(desktops), len(desktops), in.Places)}`, so the flow creates the desktop after the last one and plans again; the replan then finds the new empty desktop in the loop, with `Overflowed` true for a window that started at its home. Keep the existing `run.created` guard in `placeLocked`, which stops a second create. Update the tests that pin the old outcome: the `TestPlan` row `PastTheLastDesktopIsNoTarget` (planner_test.go:279) to expect `create: []NewDesktop{{Position: 3}}`, and `NoRoomAnywhereReleasesTheLock` (flow_test.go:459) to expect the window placed on `new3` with one `create` event instead of the `is full` warning, keeping its check that the lock is free before the command."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/kwinplace/planner.go#hubWindowsOn
    summary: Only windows of this hub's places entries count, and apply.js unmanages every window on the target desktop before it tiles the told zones, so a placement or regrid by one hub untiles another hub's lym windows on a shared desktop, while the entry asks to count lym's own windows
    fix: "Leave the code as it is and defer to the run's parent, who rules between two choices. (a) Count every hub's windows on this machine as lym's own: `hubWindowsOn` in planner.go and `hubWindowIDs` in retile.go also match the entries of the other hubs' places files, read through the machine's hub registry; that reader does not exist in kwinplace today, unverified which registry call lists the hubs' Bolt dirs. (b) Accept the per-hub reading, and record that another hub's windows on a shared desktop lose their zones when this hub places or regrids there. The decision record takes no new entry once Code-Review has begun, so the parent files a ruling for (a) as a board note for a new task."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/flow.go:237
    summary: A busy script lock (errScriptLockBusy) from Query, which many placements polling at once during lym machine start can meet, is not a transientError, so that placement is not retried and its window stays on the active desktop
    fix: "In internal/kwinplace/flow.go, wrap a busy script lock as transient where a placement queries: in `awaitWindow` after `snap, _, err := f.Query(...)` return `transientError{err}` when `errors.Is(err, errScriptLockBusy)`, and do the same in `placeLocked` after its `f.Query`. `errScriptLockBusy` is the package-level var in runner.go:55, returned unwrapped by `lockScripts` through `Query`. Add a `TestFlow_Place` row whose harness `Query` returns `errScriptLockBusy` on its first call and a snapshot after, asserting the window is placed and one `defaultRetryPause` sleep."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger door is two-way, while the places file, a record another lym binary reads, gains the homeName and homeNumber keys; the final-summary spec makes that door one-way"
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the line to `**Door:** one-way`, and rewrite the prose under it to say the places file gains `homeName` and `homeNumber`, which a revert leaves in the file and an older binary ignores and drops on its next write."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/desktophook/template.yaml:6
    summary: The config template still says a grid has at most 5 columns and at most 2 rows, caps the diff removes
    fix: "In internal/desktophook/template.yaml, change the `min_tile_width` comment to `a grid has at most floor(screen width / this) columns` and the `min_tile_height` comment to `a grid has at most floor(screen height / this) rows`, dropping `, at most 5` and `, at most 2`; add to the tiling line that a desktop is full when one more window would need a smaller tile. Keep each line's `set it per machine with ...` tail. Unverified whether a test compares the template's text; run the desktophook tests after the edit."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/flow_test.go:396
    summary: The retry of a placement whose lock stayed taken has no assertion; ALockHeldPastTheBudget checks only the final warning, and OneLockBudgetCoversEveryAcquire runs one attempt
    fix: "In `ALockHeldPastTheBudget` (flow_test.go:396), also assert that `h.sleeps` holds `defaultPlaceAttempts-1` pauses of `defaultRetryPause`, using the same `slices.DeleteFunc` filter as `AWindowThatNeverAppearsIsTriedEveryAttempt`. That fails if the busy error stops being a `transientError`."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/child.go#SpawnWatch
    summary: No test checks that SpawnWatch registers the watch under runproc.HubOwner with RoleWindowWatch, the registration that keeps it alive past a run's end
    fix: "In internal/reedcli/placewindowchild_integration_test.go, beside the test that counts `runproc.RolePlacement` records through `placementRecords` (line 92), add a check that a placed window leaves one `runproc.RoleWindowWatch` record under `runproc.HubOwner` in `fabriclayout.RunProcDir(hubPath)`: generalize `placementRecords` to take the role. Unverified that the integration test's stand-in KWin reaches a placed window; if it does not, test `SpawnWatch` directly in internal/kwinplace with a lym path that is a short-lived stand-in binary, under the tier that file's tests use."
  - id: F8
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/kwinplace/flow.go:182
    summary: The board entry lists desktop.window_command, run after placement, as a cause that can snap a run window into the active desktop's grid; the diff leaves it running after every placement, so a machine with such a command still sends run windows off their run desktop
    fix: "Leave the code as it is and defer to the run's parent, who rules between two choices. (a) Skip `afterPlace` for a window the flow put in a grid, so `desktop.window_command` runs only for a window left where it opened, and change the `window_command` comment in internal/desktophook/template.yaml to match. (b) Accept that the machine's own command may move a placed window, as the change description's design decision says."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/child.go:43
    summary: The watch is a child of the placement child until that child exits after the window command, and runproc's end walks a record's descendants by parent pid, so a run ending during the window command ends the hub-owned watch with it
    fix: "In `SpawnWatch`, start the watch through a double fork whose intermediate exits at once, so the watch is reparented out of the placement child's tree, as the child-processes pattern allows for the Slack relay. The alternative is to state in `SpawnWatch`'s doc that a run ended during the window command ends the watch. The descendant walk is at internal/runproc/end.go:397-425."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/runproc/end.go:100
    summary: subjectPassSpared leaves out RoleWindowWatch, so handing the hub root to another machine ends this machine's watches, while their windows stay open here
    fix: "Add `RoleWindowWatch` to `subjectPassSpared` in internal/runproc/end.go:100, and name it in the `EndSubject` doc's list of the roles that serve the whole hub."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/watch.go:54
    summary: A regrid whose placement lock stays taken past its bound fails once and is logged, with no retry, so the desktop the window left keeps its stale grid
    fix: "In `RegridAfterClose`, retry `f.Regrid` on the lock-busy error from `lockPlacements` up to `f.placeAttempts` times with `f.sleep(ctx, f.retryPause)` between attempts. To tell that error apart, return a `transientError` from `lockPlacements` when the lock is not taken. Add a `TestFlow_RegridAfterClose` row with the lock held, asserting the pauses."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/watch.go:36
    summary: When the worktree's entry has taken a newer window while the watched one was still open, the watched window's close builds no grid, so its desktop keeps a stale grid
    fix: "In `RegridAfterClose`, record the desktop to regrid when the watch starts instead of reading it only from the entry after the close. Pass the landed desktop id from the placement to `SpawnWatch` as a new flag, and regrid that desktop when the entry no longer names pid. Update `AnEntryThatTookANewerWindowBuildsNoGrid` to expect the grid of that desktop."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/kwinplace/doc.go:59
    summary: The package doc still says a retile's grid holds the home desktop's other windows as they stand, while only the hub's other windows take a zone now
    fix: "In internal/kwinplace/doc.go:59, change `That desktop's other windows follow as they stand` to `The hub's other windows on that desktop follow as they stand, and a window of no entry of the hub takes no zone`."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedcli/cli.go:3
    summary: The file header lists the verbs that skip the pre-run resolution without watch-window, which the diff adds to that list
    fix: "In internal/reedcli/cli.go:3, add `watch-window` to the list of verbs, and change line 4 to `None of them but retile resolves anything from the cwd; place-window and watch-window resolve their worktrees from their flags.`"
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/runproc/doc.go:9
    summary: The package doc lists the hub's own roles as RoleSync, RoleSlackRelay and RoleBoardServer, leaving out RoleWindowWatch, which the diff registers under HubOwner
    fix: "In internal/runproc/doc.go:9, add `RoleWindowWatch` to the list of the hub's own roles."
  - id: F16
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/reedcli/watchwindowchild.go#regridAfterWindowCloses
    summary: The watch's CLI wiring has no test, neither the verb resolving the prime and the retile flow nor place-window starting the watch through WhenPlaced
    fix: "Add a test in internal/reedcli that runs `watch-window` in process through `clihelp.Execute(Command(), ...)` for a pid that has already ended and a hub fixture whose prime fails to resolve, asserting exit 0 and the logged warning naming the prime. Unverified which hub fixture the reedcli tests use; follow the one placewindowchild_integration_test.go builds."
  - id: F17
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/flow.go:322
    summary: Neither the guard for desktops still missing after a create nor a failed CreateDesktops has a test row
    fix: "Add two `TestFlow_Place` rows: one whose harness `CreateDesktops` adds nothing to `h.desktops`, expecting the warning `KWin did not create the desktops` and one `create` event; one whose `CreateDesktops` returns an error, expecting that error and the window's entry settled."
  - id: F18
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/retile.go:304
    summary: No retile row finds a home by name or position after its id is gone, or checks that recordRetiled writes the home's id, name and position back
    fix: "Add a `TestFlow_Retile` row seeding `homed(1, \"gone\", 0)` with `HomeName` set to the name of an existing desktop of the harness, asserting the window is retiled onto that desktop and that its entry then holds that desktop's id, name and position from 1."
  - id: F19
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/places.go#homeIn
    summary: The branch of homeIn where two desktops share the remembered name, so the home falls back to its position, has no row
    fix: "Add to `TestUpdatePlaces_HomesFollowTheirDesktops` an entry whose `HomeName` two of the test's desktops share, with a `HomeNumber` naming a third, and expect the home at that third desktop's id."
  - id: F20
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/flow.go:201
    summary: Nothing tests that the parent deadline holds across retry attempts, so a retry after the parent wait gave up does not wait again
    fix: "Add a `TestFlow_Place` row with an unsettled parent and no window on the first attempt: after `defaultParentWait` the first attempt anchors and fails because the window did not appear, and the window appears before the second attempt. Assert that the sleeps after the first `defaultRetryPause` hold no parent poll."
  - id: F21
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/watch.go:72
    summary: Regrid's handling of a window whose placement still runs, which keeps its zone after the members, has no test row
    fix: "Add to `TestFlow_Regrid` a row seeding one entry with `SettledBy` different from its `PID`, and expect its window in the zone after the settled members and not in `Moved`."
---

### [MEDIUM] A full last desktop leaves a run window on the active desktop
**Location:** internal/kwinplace/planner.go:203
**Issue:** `Plan` creates a desktop only for a home past the last one (planner.go:165-167) and for `next` counted past the last one (planner.go:178-180). When every desktop from the start through the last one is full, it returns `every desktop from %s is full`. `placeLocked` turns that into a non-transient error (flow.go:333-334), so the window stays where KWin opened it, on the parent's desktop. With `Capacity` at 1x3 on a 1920x1080 screen at the default tiles, the fourth run window does this whenever the run desktop is the last one. The added decision (4) sends that window on to the next desktop, and the entry's Change asks that a failed placement not stay on the active desktop. `PastTheLastDesktopIsNoTarget` and `NoRoomAnywhereReleasesTheLock` pin the old outcome.

### [MEDIUM] Another hub's lym windows lose their zones on a shared desktop
**Location:** internal/kwinplace/planner.go#hubWindowsOn
**Issue:** `hubWindowsOn` (planner.go:208-223) and `hubWindowIDs` (retile.go:274-282) match only the entries of this hub's places file. `apply.js`'s `buildGrid` unmanages every window in every tile of the target desktop and manages only `input.zones`. A placement, retile or regrid by hub A on a desktop where hub B's windows are tiled therefore drops B's windows out of their zones, and B does the same to A. The added decision (1) and the Change say "lym's own windows". The change description reads that as this hub's windows, while the entry's cause text lists "other hubs included" among the windows wrongly counted. That reading needs the parent's ruling, so this is filed as a `decision`.

### [MEDIUM] A busy script lock is not retried
**Location:** internal/kwinplace/flow.go:237
**Issue:** `Runner.Query` returns `errScriptLockBusy` (runner.go:55, 222-223) when another script run holds the script lock past the wait it is given. `awaitWindow` gives it at most the window wait that is left. When `lym machine start` opens every hub's windows at once, each placement polls `Query` once a second outside the placement lock. A placement that meets the busy lock returns a plain error, and `Place` retries only a `transientError` (flow.go:165). So the window stays on the active desktop. The Change asks that a failed placement retry instead.

### [MEDIUM] The door is called two-way for a record format change
**Location:** _lym/landing/summary.md
**Issue:** The places file under `<BoltDir>/.lym/window-places/` gains `homeName` and `homeNumber` (places.go:43-44), and any lym binary that places or retiles windows of the hub reads that file. `loom-final-summary-spec.md` says the door is one-way for a record format another binary reads. The summary calls it `two-way`.

### [MEDIUM] The desktop config template still states the removed caps
**Location:** internal/desktophook/template.yaml:6
**Issue:** The `min_tile_width` and `min_tile_height` comments say a grid has at most 5 columns and at most 2 rows. `Capacity` no longer caps either (planner.go:27-32), and the added decision (3) removes the caps.

### [MEDIUM] The retry of a busy placement lock is not tested
**Location:** internal/kwinplace/flow_test.go:396
**Issue:** `takeLock` makes the busy error a `transientError` (flow.go:261), and `Place` gives each attempt a fresh budget. `ALockHeldPastTheBudget` runs every attempt but asserts only the final warning. `OneLockBudgetCoversEveryAcquire` pins one attempt. No row fails if the busy lock stops being retried.

### [MEDIUM] The watch's registration under the hub is not tested
**Location:** internal/kwinplace/child.go#SpawnWatch
**Issue:** `SpawnWatch` registers the watch under `runproc.HubOwner` with `RoleWindowWatch` (child.go:57-59), so a run's teardown leaves it to see the run's window close. No test names `RoleWindowWatch` or `WatchVerbName`. `Spawn`'s registration is checked through `placementRecords` in placewindowchild_integration_test.go.

### [MEDIUM] The machine's window command can still move a placed run window
**Location:** internal/kwinplace/flow.go:182
**Issue:** `Place` runs `afterPlace`, which runs `desktop.window_command` (desktophook/window.go:79-88), after every placement. The entry's causes name this command as one that can snap the window into the active desktop's grid, and its Change asks that a run window always reach its beam's run desktop. The change description leaves the command as a design decision of its own. The record does not settle it, so the parent rules.

### [LOW] A run ended during the window command can end the watch
**Location:** internal/kwinplace/child.go:43
**Issue:** `SpawnWatch` runs inside the placement child, from `WhenPlaced`, before the window command. The watch stays that child's child until the placement child exits. runproc's end walks a record's descendants by parent pid (end.go:397-425) and claims every one that no record of the ended owner names. For a placement child registered under a run, a teardown during the window command ends the watch too, against `SpawnWatch`'s doc.

### [LOW] A hub hand-over ends this machine's watches
**Location:** internal/runproc/end.go:100
**Issue:** `subjectPassSpared` spares the hub-wide roles `RoleSync`, `RolePush` and `RoleSlackRelay`, but not `RoleWindowWatch`. When the hub root passes to another machine, `EndSubject` ends the watches, while their windows stay open on this machine.

### [LOW] A regrid that meets a busy lock is not retried
**Location:** internal/kwinplace/watch.go:54
**Issue:** `Regrid` takes the placement lock once through `lockPlacements` (retile.go:84-97). When the lock is not free within `lockWait`, the error is logged by the verb (watchwindowchild.go:44) and the desktop keeps the closed window's grid.

### [LOW] A window replaced by a newer one leaves its desktop's grid stale
**Location:** internal/kwinplace/watch.go:36
**Issue:** `RegridAfterClose` reads the desktop to regrid from the entry once the process ends, and builds nothing when the entry names another pid. A worktree whose window was opened again while the first was still open loses the regrid of the first window's desktop when that window closes.

### [LOW] The package doc's retile paragraph still counts every window
**Location:** internal/kwinplace/doc.go:59
**Issue:** It says the desktop's other windows follow as they stand. `Retile`'s doc (retile.go:118-119) and `otherWindows` (retile.go:383-391) now give a zone to the hub's windows alone.

### [LOW] The reed CLI file header omits watch-window
**Location:** internal/reedcli/cli.go:3
**Issue:** The header names the verbs that skip the pre-run resolution, and the diff adds `watch-window` to that skip at cli.go:168 without adding it to the header.

### [LOW] The runproc package doc omits the new hub role
**Location:** internal/runproc/doc.go:9
**Issue:** The doc lists the hub's own roles, and `RoleWindowWatch` now registers under `HubOwner` (child.go:59) without being listed.

### [LOW] The watch verb's wiring is not tested
**Location:** internal/reedcli/watchwindowchild.go#regridAfterWindowCloses
**Issue:** No test runs `watch-window`, `regridAfterWindowCloses` or `watchPlacedWindow`. A broken prime resolution or flag wiring would go unnoticed.

### [LOW] The create guard and a failed create are not tested
**Location:** internal/kwinplace/flow.go:322
**Issue:** The harness's `CreateDesktops` always adds the desktops it is told (flow_test.go:527-534), so the `KWin did not create the desktops` branch and the `CreateDesktops` error return never run.

### [LOW] Retile's home lookup by name or position is not tested
**Location:** internal/kwinplace/retile.go:304
**Issue:** No retile row seeds `HomeName` or `HomeNumber`, so `planRetile`'s `homeOf`, `leftReason`'s home-gone case and `recordRetiled`'s write-back of the name and position have no row.

### [LOW] The duplicate-name branch of homeIn is not tested
**Location:** internal/kwinplace/places.go#homeIn
**Issue:** Every test desktop carries a unique name, so the fallback from an ambiguous name to the position never runs.

### [LOW] The shared parent deadline across attempts is not tested
**Location:** internal/kwinplace/flow.go:201
**Issue:** `parentDeadline` moved onto `flowRun` so a retry does not wait for the parent again. Every retry row runs with a parent already placed.

### [LOW] Regrid's handling of an unsettled window is not tested
**Location:** internal/kwinplace/watch.go:72
**Issue:** `Regrid` leaves a window whose placement still runs out of the members, so it keeps its zone after them through `otherWindows`. No row seeds an unsettled entry.

## Rejected

- Blast radius `kwinplace`: if the change is wrong, what breaks is window placement and retiling. The reed CLI edits only wire the new verb into the existing skip list and command list, so `kwinplace` covers what the diff can break.
- Watching the window's process with `proc.IsAlive`, which a zombie answers: the terminal is started by a `lym` process that exits or reaps it (reedcli/window.go:33-39), so no zombie window process is left for the watch to wait on.
- `Root-Cause:` trailer: it names the over-count, the five-by-two cap and the missing retry, all defects the diff removes.
- The default `desktop.window_placement: off`: the entry lists it as a fact, and its Change does not ask to change the default; the operator's machine places windows, as the entry's B3 and B4 observations show.
