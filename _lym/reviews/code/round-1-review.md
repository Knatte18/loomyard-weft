---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/farmrun_integration_linux_test.go#newFarmRig
    summary: "The entry's third goal point, run the farm's dependency fetch once per package, is only partly met: each test that keeps a farm of its own still pays the toolchain send and the cold build."
    fix: "The parent chooses one of two. (a) Accept the gap: the shared flows pay the setup once, and the life cycle, authentication, stalled-client, farm-status and .NET tests each still pay it, as the change description's 'The toolchain is sent once' bullet states; the parent files the remaining cut as a board note. (b) Build what is missing: a package-wide toolchain and build store that every farm server the package's tests start reads, made once per test binary. Unverified: that farmserve can share a toolchain directory between servers. The comment at internal/gatecli/farmrun_integration_linux_test.go:499-500 says a second server on the first server's test root would sweep the Go distribution that server is still unpacking, so (b) needs a farmserve-side guarantee this review did not find."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/landing/summary.md#Measurements
    summary: "The package figures the entry asks for do not show the change: the package run went from 645.3 s to 664.5 s, and the tests that keep their own farm took 2-4 times longer after; the summary blames the heavy-tree bound and the two failing .NET tests but shows no figure for either."
    fix: "The parent chooses one of two. (a) Accept the figures as they stand, since the merged flows' own time (145.8 s to 61.5 s) and the hub and server counts (12/8 to 1/1) show the cut. (b) Use the one repeat measurement the record's 'Measurement calls' entry allows, on this change, and add a figure that separates the cause: for example, the time the own-farm tests spent waiting for heavy-tree units, or the package time without the two .NET tests. A matching base figure needs a build of the parent commit, which the fixer cannot make."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmrun_integration_linux_test.go:82
    summary: "The farmRig field docs still say server is the one startFarm or reconnect last started and port the one startFarm paired on, but connect now sets server and TestFarmFlowsOnOneLiveFarm sets port through pair."
    fix: "In internal/gatecli/farmrun_integration_linux_test.go, change the server field's comment to \"server is the farm server the rig last started.\" and the port field's comment to \"port is the listener port the rig paired on.\". Change the reconnect doc at line 247 to \"reconnect starts a farm server again on the listener the rig paired, once the listener holds no farm.\""
---

### [MEDIUM] Dependency fetch is not once per package

**Location:** `internal/gatecli/farmrun_integration_linux_test.go#newFarmRig`

**Issue:** The board entry asks for three things: share one listener and farm server across the tests that only need a live farm; keep a fresh one for the tests that judge a farm's start or loss; and run the farm's dependency fetch once per package.
The diff builds the first two.
For the third, only the flows merged into `TestFarmFlowsOnOneLiveFarm` share one provisioning.
`TestFarmListenerLifeCycle` (`:394`), `TestFarmRunSurvivesAStalledClientACutServerAndALostListener` (`:900`), the farm-status test (`:1028-1029`), the authentication test and the .NET tests each still build a rig.
Each such rig pays the toolchain send and the cold build again.
The change description admits this ("Tests with a farm of their own still pay this setup each") but names no parent ruling on it.
Building the full fetch-once needs a store shared between farm servers, which the comment at `:499-500` suggests farmserve does not support.
So the parent makes this call.

### [MEDIUM] Package measurement does not show the cut

**Location:** `_lym/landing/summary.md#Measurements`

**Issue:** The entry asks for package figures before and after on one machine, and the summary gives them: 645.3 s before, 664.5 s after.
The after figure is higher.
The tests that keep their own farm slowed from 7.9 to 27.0 s, 17.0 to 30.4 s and 17.2 to 30.5 s.
The summary puts this down to waits for the heavy-tree bound and to two .NET tests that fail on five-minute timeouts in both runs.
Neither cause is shown by a figure.
The change itself could explain the slowdown: the shared test holds `farmTreeUnits` of the six-unit bound for its whole run, which is now one long run instead of many short ones.
The figures the summary does give, for the merged flows' own time and for the hub and server counts, support the cut.
Whether that evidence is enough, or the one allowed repeat run should separate the causes, is the parent's call.

### [LOW] farmRig field docs name only startFarm

**Location:** `internal/gatecli/farmrun_integration_linux_test.go:82`

**Issue:** After the split, `connect` sets `server` (`:243`), and `TestFarmFlowsOnOneLiveFarm` sets `port` straight from `pair` (`:619`).
The field docs at `:82-85` and the `reconnect` doc at `:247` still name `startFarm` as the only writer.

## Rejected

- lens:code-correctness LOW, a failure part-way through one flow cascades through the shared farm: the entry asks for exactly this sharing, and a cascade gives no false pass. Diagnosis goes to the first failing subtest, so this is the accepted cost of the design, not a defect.

## Focus departures

- "The local half of the matching flow now names this machine as host": the diff passes `--host local`, which keeps the run on this machine, rather than naming this machine as host. I judged what the diff does. The local half still runs here (`record.Host == ""`), and its log and record are still compared with the farm half's, so the test still checks what its name states.
