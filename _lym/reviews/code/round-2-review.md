---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: Both status files now come from shed's own writers, loomshed.Seed plus a shedengine.Shed run, and the facts from shedengine.RecordHaltFacts; TestListHubs still asserts the halted run, and it passes at tier1. The hand-written beam config the same helper seeds is raised as F15.
  - id: F2
    status: resolved
    answer: InboxItems skips every run with a slug that is not in flight, so neither the inbox nor OperatorCount sees a landed or cancelled run's asks, notices, pull request or sessions; TestInboxItems' cancelled hotel row, at PR-Review with a driver-dead notice, pins it.
  - id: F3
    status: resolved
    answer: haltKind maps a class stopclass.Known rejects to ClassUnnamed before Settle, and the golf row pins an unknown class as held at halt 1. Settle's level comes from AutonomyQuietly, which falls back to off, so no level panics either.
  - id: F4
    status: resolved
    answer: Every filter link of the three panels goes through filterURL, which keeps the page's other parameters; TestInboxPanel's FilterLinksKeepTheOtherPanelsFilters asserts it.
  - id: F5
    status: resolved
    answer: TestGateRows_ShowTheHubsRunOfItsListenersQueueReport reads a running listener's record through readHubGate and asserts the Held branch, the host, the other hub's run left out and the expected seconds; it passes at tier1.
  - id: F6
    status: open
  - id: F7
    status: resolved
    answer: haltEntry takes facts only from a blocked or awaiting child whose newest entry is at the current row and whose error is no precondition-unmet halt, matching the driver's haltEntryIndex.
  - id: F8
    status: resolved
    answer: An awaiting halt with no class shows waits, held and unchased; a blocked one with no class stays chased. TestInboxItems pins both.
  - id: F9
    status: resolved
    answer: LiveNotice.Since's doc and the A4 line in docs/hub-view.md both say the age is the time since the run's notices last changed.
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
    answer: readRuns appends the prime's asking sessions as an entry with no slug, and the summary's design-decision line now says so.
  - id: F13
    status: resolved
    answer: The package doc's line 3 again holds the sentence on told paths, and the file stands at the 1000-line cap.
  - id: F14
    status: resolved
findings:
  - id: F6
    carries: F6
    severity: MEDIUM
    class: decision
    location: internal/viewcli/runs.go#readPullRequest
    summary: No test runs readPullRequest, so its PR-Review gate and record paths are uncovered; the finding is held by the parent and no added entry settles it.
    fix: "The arbiter ruled on 2026-12-14 (arbiter-r1-802cd0): Accept the split coverage (a): landingshed's TestReadPullRequestFacts over records pullrequest.WriteRecord writes, plus hubview's TestInboxPanel rendering the A5 item, together meet D11's A5 criterion. The ruling's premise holds in the code: both tests exist and pass, and viewcli still may not import internal/pullrequest. The parent chooses one of two. (a) Accept the split coverage as ruled, with the end-to-end test left to the board note hub-view-now-followup-802cd0. (b) Build a test-support writer of the run's pull-request record in a package allowed to import internal/pullrequest, seed a run at PR-Review in TestListHubs and assert its A5 line on the inbox panel. No change to the target is asked until the parent chooses."
  - id: F15
    severity: BLOCKING
    class: design
    location: internal/viewcli/hubs_test.go#seedHaltedRun
    summary: seedHaltedRun writes the beam module's config by hand, hubforge.SeedBoltConfig with the literal text autonomy halts, which PATTERN-test-stand-ins forbids; a config file of another module is written only by configengine.Set over that module's template.
    fix: "In internal/viewcli/hubs_test.go seedHaltedRun, replace the hubforge.SeedBoltConfig call with configengine.Set(fabricengine.ConfigDirs(h.Location), dobbyengine.ConfigSpec(), configengine.LayerDefault, []yamlengine.KV{{Key: dobbyengine.AutonomyKey, Value: <the halts level>}}), failing the test on its error. Take the level from its named constant, beamsetting.AutonomyHalts, converted to string if its type needs it. Add the imports configengine, dobbyengine, yamlengine and beamsetting as needed. The same call shape is used for beam config in internal/beamcli/dobbydeps_integration_test.go:929, and AutonomyKey's category in dobbyengine.ConfigSpec is CategoryNone, so the default layer takes it. Unverified: whether hubgeom.AutonomyQuietly reads the default layer from the Bolt checkout's files without a Bolt commit, which SeedBoltConfig made; if TestListHubs then no longer shows the halt under the operator's count, commit the Bolt checkout after the Set as SeedBoltConfig does (fabricengine.NewBolt(h.BoardDir()).Commit). Unverified: that the test still fails once readHalt's level read is broken."
---

### [MEDIUM] readPullRequest's paths have no test, held for the parent

**Location:** `internal/viewcli/runs.go#readPullRequest`

**Issue:** No test drives `readPullRequest`, so its gate on `loomshed.NamePRReview` and the record paths it passes `landingshed.ReadPullRequestFacts` are uncovered.
The arbiter's ruling accepts the split coverage, and its premise holds in the code, but the finding is held by the parent and no added entry settles it, so it is carried as a decision.

### [BLOCKING] The halted-run fixture hand-writes the beam config

**Location:** `internal/viewcli/hubs_test.go#seedHaltedRun`

**Issue:** `seedHaltedRun` calls `hubforge.SeedBoltConfig(t, h, map[string]string{"beam": "autonomy: halts\n"})`, which `os.WriteFile`s that text into the beam module's config file (`internal/hubforge/seed.go:30-34`).
PATTERN-test-stand-ins says a config file is written by `configengine.Set` over that module's template and the test edits no byte of it; it also says no change adds a stand-in the rule forbids, so a new use of the standing kit helper is not exempt.
The autonomy level decides whether the halt is the operator's, which is what the test's `inbox 1` assertion turns on, so this config is no inert value.

## Rejected

- `verdictProducer` in `internal/viewcli/hubs_test.go` is a scripted shed producer that drives the real `shedengine.Shed` to write its own records; it scripts no particular module, so it is no stand-in for a module's records.
- `haltEntry` drops the facts of every precondition-unmet halt, though the driver does so only when `PreconditionHaltsLeaveNoEntry` is set; a batten child is a loom child, where it is always set, so no halt shows wrong facts.
- A child that ended `failed` shows as a held `halt at <row>` with no class; runfsm reads it as halted, and the view's reading matches how `unnamed` is judged at a first halt.
- The hubs panel counts the prime's sessions entry under an empty state; `countedStates` never lists it, so no count shows.

The focus questions were each settled: the halted-run assertions run in TestListHubs and pass at tier1; a done or cancelled run gives no item or count; an unknown or empty class reads as `unnamed` and a recorded one goes through `Settle`; halt facts belong to the current stop; filter links keep the page's other filters and a test asserts it; the tier1 listener test drives `readFarmQueue`'s live branch; the prime's asking sessions are listed and the summary agrees; overdue asks, farm times ahead of this clock and notice ages read right; the 4×2 hubs tile keeps one line per hub, and `internal/dobbyengine/doc.go` holds the told-paths sentence at 1000 lines.
`lym gate test` passed tier0 for hubview, viewcli and dobbyengine and tier1 for hubview and viewcli.
