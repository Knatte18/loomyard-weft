---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/viewcli/hubs_test.go#seedHaltedRun
    summary: seedHaltedRun hand-writes shed's run status records, batten's and the child's with its HaltFacts, through state.WriteJSON, which PATTERN-test-stand-ins and the record's Constraints forbid
    fix: "In internal/viewcli/hubs_test.go, stop building shedengine.Status values by hand and writing them with state.WriteJSON. Produce both status files through shed's own writers: drive a real shedengine.Shed over the run's status path with a scripted producer (internal/testkit/shedfake) that returns shedengine.Stuck at Code-Review, so the Shed itself persists the blocked state and its history entry. Then record the facts with shedengine.RecordHaltFacts(statusPath, statusLockPath, index, \"Code-Review\", facts) on that entry. Do the same for batten's record at Run-Shed. Unverified: that a Shed can be built and driven to a blocked state from a viewcli test at tier 1 without a real agent. Shed's persist methods are unexported (internal/shedengine/persist.go:65-124), so the state can only be reached by running a Shed. If that cannot be done, move the halted-run assertions to a package whose tests drive shed's writer, and keep in TestListHubs only the hub without runs."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/viewcli/runs.go#readRuns
    summary: Runs that are landed or cancelled still give A3 to A6 items, which count toward the operator's inbox count. Example — a cancelled run whose marker still holds a driver-dead key, or a cancelled run at PR-Review with its pair kept.
    fix: "In internal/viewcli/runs.go readRuns, fill run.Notices, run.Asks, run.PullRequest and run.Asking only when run.InFlight() holds (the run's state is set just above from reading.State). Leave the halt read as it is, since it is already tied to runfsm.Halted. The dobby stops watching a done or cancelled run (internal/dobbyengine/passes.go drivenNoFurther), so nothing clears its notice marker afterwards. Add one case to the existing reader test: a run whose batten record is cancelled and whose notice marker holds a key in its child's state gives no inbox item."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubview/inbox.go#haltKind
    summary: haltKind hands a class read from a run's record straight to stopclass.Settle, which panics on a class outside its table. A record written by another lym build then breaks every hubs and inbox panel request for that hub.
    fix: "In internal/stopclass/stopclass.go, add an exported reader that reports whether a class is in the settlement table, for example `func Known(class Class) bool { _, ok := table[class]; return ok }`. In internal/hubview/inbox.go haltKind, read an empty or unknown class as stopclass.ClassUnnamed before calling stopclass.Settle. Add a row to TestInboxItems with an unknown class that lands under KindHeldHalt at halt 1."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/hubview/gateruns.go#gateFilters
    summary: Each filter link is the page URL plus its own parameter alone. A gate-runs status link drops the hub filter and the reverse, against D6's status and hub filter in the URL. A link of one panel also drops every other panel's filter on the same Now page.
    fix: "Build every filter link from the page's query: in internal/hubview/gateruns.go gateFilters, internal/hubview/inbox.go Render and internal/hubview/hubspanel.go Render, clone request.Query (servePanel has already removed l, w and h), Set the link's own parameter, or Del it for the All link, and append the encoded query to layoutPageURL when it is not empty. Assert in TestInboxPanel that, with a page query holding gate-status=running, the pull-requests filter link holds both gate-status=running and inbox=pull-requests."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/hubview/gateruns_test.go#TestGateRows_ShowTheHubsRunsInFlightAndOfTheLastDay
    summary: "D6's acceptance criterion asks for a listener state record whose queue report holds this hub's run and another hub's. The test hands gateRows a hand-built farmQueue, so no test covers readFarmQueue's Held check, its host from Farms[0].Machine or its conversion of the holders and ExpectedSeconds."
    fix: "Drive readFarmQueue over a real listener's state record. internal/testkit/farmkit starts the real farm listener in the test's process and connects a farm server to it. Add a test, at the tier farmkit's tests run in, that reads the hub's listener through readHubGate while one run of this hub and one of another worktree hold the farm, and asserts the farm row with the farm's host and the other hub's run left out. Unverified: which tier farmkit's tests need, and whether a farm server binary is available to this package's tests (farmkit takes the built binary from the test). If it is not, keep the current test and add none."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/viewcli/runs.go#readPullRequest
    summary: "D11's acceptance criterion asks for a test that renders an A5 item from a landingshed pull-request record in a test hub. Coverage is split: landingshed tests the read, and hubview renders a hand-built HubRun. No test runs readPullRequest, so neither its PR-Review gate nor its record paths are covered."
    fix: "A viewcli test cannot write the record. pullrequest.WriteRecord is the only writer, and PATTERN-github-auth bars viewcli from importing internal/pullrequest, tests included. landingshed exports no writer. The parent chooses one of two. (a) Accept the split coverage: landingshed's TestReadPullRequestFacts plus hubview's TestInboxPanel. (b) Build a writer the view's test may reach: a test-support writer of the run's pull-request record in a package allowed to import internal/pullrequest. Then seed a run at PR-Review in TestListHubs and assert its A5 line on the inbox panel."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/viewcli/runs.go#readHalt
    summary: readHalt always takes the child's newest history entry as the halt's. A precondition-unmet halt appends no entry, so it shows an earlier verdict's class, count and cause, and is filed under A1 or A2 by that old class.
    fix: "In internal/viewcli/runs.go readHalt, take the facts only when the newest entry records a halt of the current stop: its HaltFacts.Halt is non-empty and its Producer equals the child's CurrentProducer. Otherwise leave Class, HaltsAtRow and StuckCause empty. Since stays the entry's time when the entry is at the current row, and zero otherwise."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubview/inbox.go#haltKind
    summary: An awaiting stop that the driver leaves outside the settlement table, such as a wait by design, records no class. The view reads it as unnamed at halt 0 and lists it under the halts others settle, with a chase time, though no settler holds it.
    fix: "In internal/hubview/inbox.go, give a halt with an empty Class and HaltsAtRow 0 neither the held-halt chase time nor a settler. List it under KindHeldHalt without ChaseAfter, and give haltDetail the text `waits` in place of the class. Keep a halt with a recorded class as it is."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/runnotice.go#LiveNotices
    summary: Every live notice of a run takes the marker file's mtime as its Since. Each marker rewrite resets the age of every older notice, which misorders the inbox's oldest-first list.
    fix: "In LiveNotices, keep the marker's mtime as Since; that is the only time the marker holds for every condition. Change the LiveNotice.Since doc comment and the A4 line in docs/hub-view.md to say the age is the time since the run's notices last changed. The key's stamp is the episode's since only for driver-dead (noticeKey's doc), so it cannot serve every condition."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubview/inbox.go:919
    summary: An open ask past its deadline, whose state has not yet turned timeout, shows `due in -2m0s`.
    fix: "In inboxPanel.Render, when left is below zero set line.Due to `overdue ` followed by formatSpan(-left), and change the template to print .Due without the `due in` prefix, adding that prefix in Go for a deadline still ahead. Keep DueNear true for both."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubview/gateruns.go#runProgress
    summary: A farm run whose Since, taken from the farm's clock, is ahead of this machine's clock gives a negative elapsed time, a negative SVG width and the text `-3s / 4m0s`.
    fix: "In runProgress, read a negative elapsed as 0 before the comparisons. Do the same in waitProgress for a negative wait. Add a row to TestRunProgress with elapsed -3s and expected 4m that wants Text `0s / 4m0s`, Bar true and Fill 0."
  - id: F12
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/viewcli/runs.go#readRuns
    summary: A6 lists only sessions under the task worktrees of batten runs on this machine. Asking sessions under the hub's prime, such as an orch's, never show, and nothing in the record narrows A6 so.
    fix: "In internal/viewcli/readRuns, or in a sibling read the inbox calls, also read the prime's sessions with shuttleengine.ReadSessionStates over fabricengine.ConfigDirs(prime) and prime.AnchorPath(), and add each asking one as an AskingSession. The run fields stay empty, and the strand name serves as the item's name. Remove from _lym/landing/summary.md the design-decision line that orch sessions are not listed."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/doc.go:3
    summary: The package doc drops the still-true sentence that its caller tells it every path it touches, only to stay within the 1000-line cap. The engine-side statement of PATTERN-cwd-resolution goes with it.
    fix: "Restore the line `// Its caller tells it every path it touches.` after line 2 of internal/dobbyengine/doc.go. Fold the new LiveNotices sentence into the preceding bullet's second line, so the file stays at 1000 lines."
  - id: F14
    severity: LOW
    class: consistency
    origin: handler
    location: internal/hubview/templates/hubs.html:46
    summary: D5 says the 4×2 hubs tile keeps one line per hub with its counts. The template still prints the hub's heading, a path line and a counts line per hub at two rows, so a two-row tile shows about one hub.
    fix: "In internal/hubview/templates/hubs.html, when .RunLines is false, put the counts in the h3 after the inbox badge and leave out the path paragraph. Keep the cause lines. Extend the 4×2 assertion of TestHubsPanelShowsRuns to want no `/hubs/aa</p>` in the small render."
---

### [BLOCKING] The viewcli test hand-writes shed's run records

**Location:** `internal/viewcli/hubs_test.go#seedHaltedRun`

**Issue:** `seedHaltedRun` builds `shedengine.Status` values for batten's record and the child's by hand and writes them through `state.WriteJSON`.
The child's record includes the `HaltFacts` that `sheddriver`'s `recordHalt` computes in production.
PATTERN-test-stand-ins: "A test never hand-writes another module's state, records, config or output", and "A record of another module is written by that module's own writer".
The decision record's Constraints bind that entry.
Other tests in the repository do the same, but the rubric ranks a rule written in PATTERN above a convention inferred from the surrounding code.
Shed's writers exist: `Shed`'s persist methods and the exported `shedengine.RecordHaltFacts`.

### [MEDIUM] Runs that ended still fill the inbox and its count

**Location:** `internal/viewcli/runs.go#readRuns`

**Issue:** `readRuns` reads notices, parent asks, the pull request and asking sessions for every batten run, whatever its state.
`InboxItems` does not filter by `InFlight` either.
The dobby stops watching a done or cancelled run (`drivenNoFurther` in `internal/dobbyengine/passes.go`), so a `driver-dead|running|…` key stays in a cancelled run's marker.
That key still matches the child's last state, which stays `running`.
A run cancelled at PR-Review with its pair kept keeps its A5 item.
Each of these items counts in `OperatorCount`, so the hub's inbox badge stays red for runs nobody can act on.
The research item A4 names notices "for live runs".

### [MEDIUM] An unknown halt class panics the hubs and inbox panels

**Location:** `internal/hubview/inbox.go#haltKind`

**Issue:** `stopclass.Settle` panics on a class outside its table (`internal/stopclass/stopclass.go:169-172`).
`haltKind` passes it the class read from a run's history entry, and runs other lym builds wrote are records this server must tolerate.
A server built before a new class is added then fails every request for the hubs panel, which reads every hub, and for that hub's inbox.

### [MEDIUM] Filter links drop the other filters on the page

**Location:** `internal/hubview/gateruns.go#gateFilters`

**Issue:** Every filter link is `page + "?" + <its own parameter>`.
D6 asks for a status and hub filter in the URL, but choosing a status drops the hub and choosing a hub drops the status.
The Now layout now holds three panels whose filters share one page URL, and any panel's link clears the others' filters.
The same holds in `inbox.go` `Render` and `hubspanel.go` `Render`.

### [MEDIUM] No test covers the farm listener read D6's criterion names

**Location:** `internal/hubview/gateruns_test.go#TestGateRows_ShowTheHubsRunsInFlightAndOfTheLastDay`

**Issue:** The test sets `gate.farm` to a hand-built `farmQueue` after `readHubGate`.
`readFarmQueue` is reached only with no listener running.
Nothing tests the live branch: `farmlisten.Held`, `ReadState`, the host from `Farms[0].Machine`, or the holder and queued conversion.
D6's acceptance criterion names a listener state record that holds this hub's run and another hub's.

### [MEDIUM] D11's A5 criterion has no end-to-end test, and none can be written without a writer

**Location:** `internal/viewcli/runs.go#readPullRequest`

**Issue:** D11's criterion asks for a test that renders an A5 item from a `landingshed` pull-request record in a test hub.
`readPullRequest` has no test: not its PR-Review gate, not its record paths under the task worktree.
The record's only writer is `pullrequest.WriteRecord`, and PATTERN-github-auth bars `viewcli`, its tests included, from importing `internal/pullrequest`.
Closing the gap therefore needs a choice from the parent.

### [LOW] A precondition-unmet halt shows an earlier halt's facts

**Location:** `internal/viewcli/runs.go#readHalt`

**Issue:** The driver's `haltEntryIndex` says a precondition-unmet halt leaves no entry, "so the newest entry of such a stop belongs to an earlier verdict".
`readHalt` reads the newest entry regardless.

### [LOW] A wait by design is listed as a halt another settler holds

**Location:** `internal/hubview/inbox.go#haltKind`

**Issue:** `classOf` returns "" for an awaiting stop outside the table, and no facts are recorded for it.
The view reads it as `ClassUnnamed` at halt 0, which is a held halt with a chase time that never applies.

### [LOW] Every notice of a run shows the marker's age

**Location:** `internal/dobbyengine/runnotice.go#LiveNotices`

**Issue:** `Since` is the marker file's modification time for every key, so a rewrite resets each older notice's age.
The docs present the age as the notice's own.

### [LOW] An overdue ask reads "due in" a negative span

**Location:** `internal/hubview/inbox.go:919`

**Issue:** `left` goes negative once the deadline has passed, and the line reads `due in -2m0s`.

### [LOW] A farm clock ahead of this one gives a negative bar

**Location:** `internal/hubview/gateruns.go#runProgress`

**Issue:** `elapsed` comes from the farm's `Since`, which another machine's clock stamped.
A negative value gives a negative `Fill`, which renders as a negative SVG width.

### [LOW] A6 leaves out the prime's asking sessions

**Location:** `internal/viewcli/runs.go#readRuns`

**Issue:** Sessions are read only under task worktrees that stand on this machine.
The spec's A6 names any session in state `asking`.

### [LOW] The dobbyengine package doc loses a true invariant

**Location:** `internal/dobbyengine/doc.go:3`

**Issue:** The sentence was cut only for the file-length cap, and `LiveNotices` itself follows it.

### [LOW] The two-row hubs tile is not one line per hub

**Location:** `internal/hubview/templates/hubs.html:46`

**Issue:** At height 2 the template drops only the run lines.
Each hub still takes a heading, a path line and a counts line.

## Focus notes

- **Reads on refresh.** `burlerengine.ReadParentAsks` writes the live ask record, once, when only its tracked copy stands. It does so through the module's own writer, so this is not raised as a defect.
  The other reads take shared locks only: `state.ReadJSON`, the slot probes and `farmlisten.Held`.
  No read reaches past this machine's records.
  `fabricengine`'s origin reads use already-fetched refs.
- **haltKind against the other callers of Settle.** Passing 0 for lym's settles does not change the operator verdict (`stopclass.go:176-180`).
  The level read falls back to `off`, as the driver's `level()` does.
- **D7.** `RecentRunHistory` and `Expected` match the chooser's reading.
  The view passes `other` as "" while no listener is held, and the chooser then computes nothing at all.
- **D6 joins.** Holders, waiters and farm entries all name the tier as `tierN`.
  A farm entry names its caller's worktree root, which `worktreeRoot` matches.
- **OpenMaps on `view.layouts`.** Reading `configengine`'s spec, the layer category of `layouts` is unchanged, and tile keys are still checked by `hubview`'s layout validation.
  No loosening was found.
