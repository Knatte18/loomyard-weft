---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/farmrun_integration_linux_test.go#lymVariablePrefix
    summary: The new constant lymVariablePrefix = "LYM_" declares a second time the name envconfig already declares as reservedPrefix, against PATTERN-code-conventions' one-named-constant rule.
    fix: "In internal/envconfig/config.go rename the unexported constant reservedPrefix to the exported ReservedPrefix and update its uses on the validation line in LoadConfig's variable loop (the strings.HasPrefix check and the error message's argument). Then delete the lymVariablePrefix constant from internal/gatecli/farmrun_integration_linux_test.go and have callEnv test strings.HasPrefix(name, envconfig.ReservedPrefix). The test file is package gatecli, and gatecli already imports internal/envconfig (run.go, cli.go), so the import adds no cycle."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/passes.go:303
    summary: A named run that a narrowed RunsOf read leaves out (its seed, parent, status, records or act inputs did not read) is dropped by mergeListing while listingKept stays true, so it stays out of every listing until a probe tick or another write to its own status, and recordOwed drops its state entry meanwhile.
    fix: "In listRuns, after RunsOf succeeds, compare named with fresh: when a slug of named that d.listedRuns held is absent from fresh, set d.listingKept = false before returning the merged listing, so the next tick reads every run. A run that left is then dropped by that full listing, and a run whose read failed for a moment comes back. Add a row to TestDrivePasses_ReadsAgainOnlyTheRunsThatChanged in which RunsOf leaves out a named run that still exists, and assert that the next non-probe tick with no change lists it again."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/passes_test.go#TestDrivePasses_ReadsAgainOnlyTheRunsThatChanged
    summary: The full-read conditions the commit message and doc.go name have no test. Removing owesAll from listRuns' condition, the !scheduling reset of listingKept in tick, the nil-changed fallback, or the listingKept=false after a failed full Runs listing fails no test.
    fix: "Add rows or subtests to TestDrivePasses_ReadsAgainOnlyTheRunsThatChanged, each of which first ticks once, moves every fake run to Land and names one run in h.changes: (1) d.owesAll set before the second tick, which must list both runs at Land; (2) a tick held by a standing anchor move, an adopt hold or an owed catch-up, followed by a scheduling tick, which must list both at Land; (3) h.d.changed set to nil, which must list both at Land; (4) the full Runs listing failing on the probe tick, followed by a non-probe tick, which must list both at Land. Unverified: which of the harness's seams can hold the scheduling for row 2 without a real hub; when none can, drive it through the loop harness of loop_test.go instead."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/pairteardown/runread.go#NewRunListing
    summary: The Goal's point to reuse one repository handle per tick is not built, so the gitrepo.New per read stays. The change description defers it as a measured follow-up, and no Added after Discussion entry records that deferral.
    fix: "Two choices for the parent: accept the deferral and file the handle reuse as a board note for a new task, leaving the code as it is; or build it here by opening one repository handle per listing in NewRunListing and passing it to the fabric reads the runReader makes (taskBranchOnOrigin, childOnOrigin, parkedOnOrigin, codeTip, originParentHolds, localParentHolds). Unverified: whether those fabricengine functions accept a caller's handle today. That was not read, and when they do not, the second choice changes their signatures for every caller."
  - id: F5
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: The Goal's point to profile first and split the cost was skipped, and no commit or doc carries before or after figures for the narrowed tick.
    fix: "Two choices for the parent: accept the skipped profile, leaving the description's reason in place; or measure one run listing on a hub before and after this branch, as docs/research/hub-services-cpu-profile.md measured it (CPU-seconds and git process count), and add both figures to the change description's design-decisions bullet."
  - id: F6
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/battencli/dobbyreads.go#DobbyRunsOf
    summary: DobbyRunsOf decodes board.json's entries itself, and its RunListing decodes them again for the run reads, so a listing still reads the board's entries twice, against the Goal's one board read.
    fix: "Have NewRunListing take the entries its caller already read: add an entries map[string]boardengine.Task parameter (or the []boardengine.Task) that the listing's board function looks a slug up in, drop its own sync.OnceValues ReadTasks, and pass DobbyRunsOf's entryOf map in. Update TestRunListing_ReadsEveryRunAgainstItsFirstBoltReading's calls to pass the entries read with boardengine.ReadTasks(h.BoardDir()). Unverified: that geom.BoardDir and fabriclayout.BoardDir(prime.HubPath) name the same directory for a beam's dobby. When they do not, keep the listing's own read and drop this finding's change."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/beamcli/dobbywatch_test.go#TestOpenDobbyWatch_ReportsTheRunsThatChanged
    summary: No test fails when take stops forgetting what it returned. The test merges slugs across takes and checks only All on its second change, so a stale slug or a stuck All passes.
    fix: "After the board write's awaitChanges, assert that the slugs gathered for that change do not hold a. Gather that change from a fresh WatchChanges, as awaitChanges already does, and compare its Slugs with nil. Unverified: that the test then fails once take stops clearing changedRuns."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/loop.go:346
    summary: No test passes a non-nil changed through Deps.Watch into daemon.run, so dropping the assignment of d.changed, which silently restores a full read on every tick, fails no test.
    fix: "In loop_test.go, add a subtest to TestRun_LockOwnerAndWakeups whose Deps.Watch returns a changed func reporting one slug, with Runs and RunsOf counting their calls. Assert that a non-probe tick after the first calls RunsOf with that slug and not Runs."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/pairteardown/runread_integration_test.go#TestRunListing_ReadsEveryRunAgainstItsFirstBoltReading
    summary: The equality assertion against ReadRun takes its expected value from code that shares runReader.read, and the pair has no board entry, so the board lookup NewRunListing replaces is never compared.
    fix: "Replace the final ReadRun comparison with literal expectations: give the run a board entry whose status is done, then assert that listing.Read returns records.BoardDone true and records.Released false. Unverified: which hubforge or boardengine helper writes that entry in this test's hub. When none fits, drop the ReadRun comparison."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/passes_test.go#TestDrivePasses_ReadsAgainOnlyTheRunsThatChanged
    summary: The mergeListing branch that appends a fresh run the kept listing lacks has no row, so dropping that loop fails no test.
    fix: "Add a row whose second tick has RunsOf answer a run c, named in h.changes, that the first tick's listing did not hold, and assert that the listed producers hold c beside the kept runs."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/loop.go#WatchChanges
    summary: The WatchChanges.All doc and the doc.go paragraph list board.json, the pause records and the runs directory as the changes that touch every run, but a change of the hibernate request's directory sets All too.
    fix: "In loop.go's WatchChanges.All doc and in internal/dobbyengine/doc.go's paragraph on the narrowed tick, add the hibernate request to the list of changes that touch every run."
---

### [BLOCKING] A second named constant for the lym variable prefix

**Location:** `internal/gatecli/farmrun_integration_linux_test.go:235`

**Issue:** `PATTERN-code-conventions` requires a name that can go stale to be one named constant, declared once and referenced everywhere.
`internal/envconfig/config.go:34` already declares `reservedPrefix = "LYM_"` for lym's own variables.
The farm test declares `lymVariablePrefix = "LYM_"` beside it.

### [MEDIUM] A run a narrowed read leaves out stays out of the listing

**Location:** `internal/dobbyengine/passes.go:303`

**Issue:** `battenRunsWhere` and `DobbyRunsOf` leave out a run whose seed, parent, status, records or act inputs do not read, with a Warn.
`mergeListing` then drops the named run, and `listRuns` keeps `listingKept` true.
No later non-probe tick names it again unless its own status changes.
Until the next probe tick, `recordOwed` deletes its state entry and every reader of `d.listedRuns` skips it.
Before this change, the next wake of any kind listed it again.
The read follows a write to the run's own status, so it lands while a pass is writing, the likeliest moment for a transient failure.

### [MEDIUM] The full-read conditions have no test

**Location:** `internal/dobbyengine/passes_test.go` `TestDrivePasses_ReadsAgainOnlyTheRunsThatChanged`

**Issue:** The test covers a named change, an `All` change, a probe tick, no change, a run that left, a pass exit and a failed narrowed read.
Four conditions it does not cover: owing every run a full pass, a tick after held scheduling, a nil `changed`, and a failed full listing.
The commit message and `doc.go` name each of them, and breaking any of them fails no test.

### [MEDIUM] Repository-handle reuse deferred without a parent ruling

**Location:** `internal/pairteardown/runread.go` `NewRunListing`

**Issue:** The Goal asks to reuse one repository handle per tick.
The change description defers it to a measured follow-up, and the record has no entry that accepts the deferral.
Whether to build it now or file it is the parent's call.

### [LOW] The cost was not profiled first

**Location:** `_lym/landing/summary.md`

**Issue:** The Goal says to profile first and split the cost.
The description says the process has no CPU profile hook, and no figures exist for the narrowed tick.

### [LOW] The board's entries are still read twice per listing

**Location:** `internal/battencli/dobbyreads.go` `DobbyRunsOf`

**Issue:** `DobbyRunsOf` reads `boardengine.ReadTasks(geom.BoardDir)` for its views.
`NewRunListing` reads `ReadTasks` again for the run reads, and `ReadOwners` decodes the same `board.json` a third time.
The Goal asks for one board read per tick.

### [LOW] The watch test does not pin that take forgets

**Location:** `internal/beamcli/dobbywatch_test.go` `TestOpenDobbyWatch_ReportsTheRunsThatChanged`

**Issue:** `awaitChanges` merges slugs across takes, and the board step checks only `All`.
A `take` that never clears `changedRuns` or `changedAll` passes.

### [LOW] The loop's wiring of changed has no test

**Location:** `internal/dobbyengine/loop.go:346`

**Issue:** Every loop test returns a nil `changed`, and the narrowed harness sets `d.changed` directly.
Nothing pins that `daemon.run` stores the function the watch returns.

### [LOW] The listing's equality assertion is tautological and misses the board path

**Location:** `internal/pairteardown/runread_integration_test.go` `TestRunListing_ReadsEveryRunAgainstItsFirstBoltReading`

**Issue:** The expected value comes from `ReadRun`, which shares `runReader.read` with `RunListing.Read`.
`hubforge.AddPair` writes no board entry, so both sides take the not-found board path.
The lookup `NewRunListing` swaps in is never compared.

### [LOW] mergeListing's append of a run the kept listing lacks has no row

**Location:** `internal/dobbyengine/passes_test.go` `TestDrivePasses_ReadsAgainOnlyTheRunsThatChanged`

**Issue:** Every row starts from both runs listed, so the branch that adds a fresh run the kept listing lacks is never reached.

### [NIT] The docs of All leave out the hibernate request

**Location:** `internal/dobbyengine/loop.go` `WatchChanges`

**Issue:** `dobbyWatchDirs` gives the hibernate request's directory no slug, so a change there sets `All`.
The `All` doc and `doc.go` name only `board.json`, the pause records and the runs directory.

## Rejected

- code-scope's finding 4, that the gatecli farm-test changes are unrequested scope: the change's own verification needed them, because an inherited `LYM_` variable kept the prebuilt tier off the farm and the subtest raced the farm's connection. An edit forced by verifying a traced change is not unrequested scope. Their constant is F1's subject.
- code-tests' F6, that no test calls `DobbyRunsOf` with a slug naming no run: `battenRunsWhere` skips such a slug through the same `!found` seed branch it always had. The narrowed path's handling of a run that left is pinned by `ANamedRunNoLongerListedLeavesTheListing`, so the new code has no uncovered behavior here.
