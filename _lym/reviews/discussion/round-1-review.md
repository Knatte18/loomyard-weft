---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:42
    summary: D2's fact struct filled by the caller before the decision cannot keep the Bouncer's lazy, branch-only and post-effect reads, so its no-change-of-behaviour promise has no bound and breaks on the hard-cap retire path
    fix: "In D2, after the sentence ending \"the caller keeps its reads and effects and acts on that value.\", add: \"A read that today runs only on some branches, or after an effect of the same call, keeps its branch and its order: the decision is split into ordered stages, each a pure function over the facts read before it, and the caller makes each read and effect between stages in the order the merge base makes them. A fact carries its read's error as a value, and a stage consults it only on the branch that reads it today. In `shedadapters` this holds for the Bouncer's settle path: the `LiveRed` and `Bounces` seam calls, the previous round's decision and ledger reads, and the escalation-record read after the continue is retired at the hard cap stay on their current branches. A rule whose branches cannot be staged so keeps its flow test (D4) and gets no row.\" In the `Review: D2` criterion, after \"only extracts the decision and calls it,\", add: \"no seam call, file read or write runs on another branch or in another order than at the merge base, checked on the hard-cap retire path and on the replay of a round whose escalation record exists,\"."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:196
    summary: The D2 criterion asks each moved rule's table to hold every case the deleted flow tests asserted, a test asked per case that the test-economy rule does not admit and that D5's past-finding deletion contradicts
    fix: "In the D2 acceptance criterion, replace \"whose rows hold the cases the deleted flow tests asserted,\" with \"whose rows reach each branch of the rule once, plus a row for each deleted case that broke before or guards a record or run state,\". In D5's Deleted list, add the bullet \"A case of a moved rule past one row per branch, unless it broke before or guards a record or run state.\" In the `Review: D5` criterion, after \"or a past finding with no kept break\", add \", or a case past its rule's branch rows\"."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:59
    summary: TestGoDriver_Settle's settle-record, seam-order and hand-back assertions and its no-group rows, which hold PATTERN-shed-driver's nil-group rule, have no home once each case becomes a decideDrive row
    fix: "In D2's `sheddriver` bullet, replace \"each `TestGoDriver_Settle` case becomes a row\" with \"each `TestGoDriver_Settle` case whose outcome `sheddriver.decideDrive` or one of its fact functions decides becomes a row\". In D4's `sheddriver` bullet, replace \"one loop flow over its rig through a re-step, a tackler call, an arbiter call and a hand-back.\" with \"one loop flow table over its rig through a re-step, a tackler call, an arbiter call and a hand-back, asserting the settle records the loop appends and what the hand-back leaves on disk, with one row per optional `Deps` group left nil that pins the stop meeting the later rows unchanged, as `PATTERN-shed-driver` states.\" In the D4 acceptance criterion, add: \"the `sheddriver` flow holds a nil-group row per optional `Deps` group;\"."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:87
    summary: The red-first verdict per label, record and exit code is asked for as D2 tier0 rows and again in D4's tier1 red-first table, with no line between them
    fix: "In D4's `loomshed` `tier1` sentence, replace \"and one table each for the clean gate and the red-first gate.\" with \"one table for the clean gate, and one red-first table holding only the cases that need real git, the hold that runs nothing until a commit or the record lands and the final on the held tree; the per-label verdict, record and exit-code cases move to D2's `tier0` rows.\""
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:148
    summary: D7's before cost rows vanish from package_costs once a later tier1 call of the slug runs, since latest keeps only the newest row per package and tier, and its fallback finds no row under --slug
    fix: "In D7, after \"that the run makes before its first change to them.\", add: \"Right after that call the run copies each package's before row, its `tier1` git calls, processes and measured time, into the change description's figures, before any card runs, since `package_costs` keeps only each package's newest row per tier.\" Replace \"a package whose before call left no such row states its newest `tier1` row instead, with that row's measured time.\" with \"a package whose before call left no such row states the newest `tier1` row of `lym gate report` without `--slug`, with that row's measured time and host, and D6 judges it against that row.\" In Notes for the plan writer, extend the second bullet with \"and the card that makes it records the before rows as D7 says.\"."
  - id: F6
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:136
    summary: A package whose tier1 tests all move to tier0, as D6 asks, gets no after row from a tier1 call, so D6's at-most-before comparison has no after figure
    fix: "In D6, after \"its figures before,\", add: \"and a package that holds no `tier1` test after the cut states 0 `tier1` git calls and processes after, with that reason, in place of a row.\"."
  - id: F7
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:45
    summary: D2's bound covers calls only, but the daemon-wakeups guard scans named wait files for sub-second duration literals, which a moved rule would carry out of its sight
    fix: "In D2's Bound sentence, after \"makes no gate, verify-tree, git or file call\", add \"and carries no duration literal or `MS`/`Ms` constant out of a file that `cmd/lym/daemonwakeups_test.go`'s wait-file list names\"."
  - id: F8
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:150
    summary: D7's rule that a row measured after the call's start proves the call ran the tests rests on lym gate report's behaviour without the observed result or its pin
    fix: "In D7, after \"which shows the call ran the package's tests rather than a cached result;\", add the sentence \"Pinned in `internal/gatecli/report.go`, which sets a row's `measured` to its tier run record's start, and `internal/gatecli/counters.go`, which leaves a package the test cache answered out of the record's costs; a carried tier's record, built in `internal/gatecli/run.go`, holds no costs.\"."
---

### [BLOCKING] D2's fact struct cannot keep the Bouncer's read order

**Location:** `_lym/discussion/decision-record.md:42`, D2 and the `Review: D2` criterion.

**Issue:** D2 has the caller fill a fact struct and then act on one decision value, and Scope promises no change of behaviour.
The Bouncer families D2 names read lazily and between effects.
`settleUndecided` calls `LiveRed` only on the auto-accept branch (`internal/shedadapters/bouncer.go:1436-1438`).
`softCapRule` reads the previous round's decision and ledger only for round 2 or later after a recorded continue, and escalates on each read error (`bouncer.go:1515-1526`).
`settleUnconverged` runs `retireContinue`, which archives the escalation record, before `escalateRecording` reads it again (`bouncer.go:1328-1331`, `:1663`).
`escalateRecording` calls `OnHalt` before its lazy `state()` read (`bouncer.go:1673-1680`).
If the escalation-record fact is filled up front, the hard-cap path returns the archived record's old cause and never records a hard-cap escalation.
Reads moved up front call seams and surface read errors on branches that never made them.
The record states no rule for this, and the review criterion has nothing to check it against.
Every lens found this; it is kept once.

### [MEDIUM] The D2 criterion asks a row for every deleted case

**Location:** `_lym/discussion/decision-record.md:196`.

**Issue:** "rows hold the cases the deleted flow tests asserted" asks for a row per case.
The test-economy rule gives a case a row of its own only when it broke before or guards something critical, and says a table need not hold a row for every item (`loom-fragment-test-economy.md:18-22`).
D5 deletes past-finding cases and cites that rule, so the two decisions contradict on the same case.
As written, the cut keeps most deleted cases as rows, against the entry's goal.

### [MEDIUM] `TestGoDriver_Settle`'s effect and no-group assertions lose their home

**Location:** `_lym/discussion/decision-record.md:59`, with D4's `sheddriver` flow.

**Issue:** `TestGoDriver_Settle` pins seam order, appended settle records and what a hand-back leaves on disk, and its no-group rows pin `PATTERN-shed-driver`'s nil-group rule (`internal/sheddriver/drive_test.go:67-68`, `:263`).
`decideDrive` returns an action, a wait, a friction note and board sync, and `driveFacts` holds no wired-group fact except `BoardSync` (`internal/sheddriver/driverules.go:195-223`).
The nil-group branches are decided in `drive.go` outside it.
D4's one loop flow has no nil-group case, so a run-state record and a PATTERN rule end up with no test.

### [MEDIUM] Red-first verdicts are asked for at two tiers

**Location:** `_lym/discussion/decision-record.md:87`, with D2's `loomshed` bullet at line 54.

**Issue:** D2 moves "the red-first verdict per label, record and exit code" to `tier0` rows.
That phrase is the existing `tier1` test `TestRedFirstGate_VerdictPerLabelRecordAndExitCode` (`internal/loomshed/redfirstgate_test.go:18-19`).
D4 also keeps a red-first table at `tier1`, and D6 moves to `tier0` any rule a row can hold.
The record never says which cases stay at `tier1`.
The hold and held-tree tests at lines 310 and 349 are the ones that need git.

### [MEDIUM] D7's before rows are not kept

**Location:** `_lym/discussion/decision-record.md:148`.

**Issue:** `package_costs`' `latest` keeps one row per package and tier, the newest (`internal/gatecli/report.go:328-331`).
The cut's own card and batch gates write newer `tier1` rows for the six packages, so the before rows are gone from the verb by the time the change description is written.
Under `--slug test-cut-shed` today every `latest` is null, so the fallback "its newest `tier1` row" finds nothing before the run's own calls.

### [LOW] A package left with no `tier1` test has no after figure

**Location:** `_lym/discussion/decision-record.md:136`.

**Issue:** `shedrecipe`'s only `tier1` tests are its two `entries_*_integration_test.go` files, and D6 moves to `tier0` any `tier1` rule a row can hold.
Once they go, `lym gate test` leaves the package out of the `tier1` targets.
The covered `tier0` run keeps the test cache (`_bolt/_lym/config/gate.yaml:13`, `:27`), and a cached package records no cost, so D6's comparison has no after row.
The figure is 0 by construction, but the record does not say so.

### [LOW] D2's bound misses the wake-literal guard

**Location:** `_lym/discussion/decision-record.md:45`.

**Issue:** `cmd/lym/daemonwakeups_test.go` scans named files for sub-second duration literals and `MS`/`Ms` constants, not for calls.
Its list includes `internal/sheddriver/drive.go` and `internal/shedverbs/loopwait.go`, `loop.go` and `status.go` (lines 40 and 60-63).
A moved rule carrying such a literal would leave the scan.
No decision code in those files holds one today, so the risk is low.

### [LOW] D7's measured-time rule is unpinned

**Location:** `_lym/discussion/decision-record.md:150`.

**Issue:** The rule holds in the code: `measured` is the tier run record's start (`internal/gatecli/report.go:330-331`), a cached package records no cost (`internal/gatecli/counters.go:336`), and a carried record is built with no costs (`internal/gatecli/run.go:745`).
The record states the behaviour without this pin, so a later round would check it again.

## Rejected

- interactions finding 2, a Bouncer flow covering the rows' behaviour twice: D4's last paragraph and its rationale already limit flows to exported outcomes and the wiring the D2 rows leave out. A broad flow asserting its end outcome is what the test-economy rule admits.
- bound-breaker finding 6, a stale Constraints table: the `tier2` rows it cites are another tier's figures, not a newer `tier1` measurement. The table names its source and is used for scale only.
- bound-breaker's open question, whether a plain `--tier 1` call records costs: `internal/gatecli/ratchet.go:80-82` turns the ratchet on inside a hub for any call with no filter flag, copies or checkout root, so such a call records its costs.
- Focus check that held: D5's Kept names, their files and the pattern files that cite them all exist as stated. So do the ratchet entries D2 names (`bouncer.go` 2272, `drive.go` 1035) and the `loomshed` tree-sitter entry D4 keeps true.
