# Decision record — test-cut-shed

## Goal

Cut the tests of `internal/shedadapters`, `internal/loomshed`, `internal/shedrecipe`, `internal/shedengine`, `internal/shedverbs` and `internal/sheddriver`
to table tests of pure rules and a few broad flows,
following the fabric engine's cut (commits `836cd4121`, `762fdbfba`, `42172d7c2`, `1031baff2`, `de651725f`).
Each package keeps every rule tested, in a table row or a kept flow, and loses the narrow tests those cover,
the tests that re-check a lower package's rule, and the tests that pin wording or one past finding.

## Scope

In:

- The six packages' test files, test helpers and testdata.
- Production code of those six packages only where a rule moves into a pure function (D2), with no change of behaviour.
- The ratchet entries of `cmd/lym/filelength_test.go` for a production file of the six packages that a rule move shrinks (D2).
- Text that names a test, helper or fixture the cut removes (D8).

Out:

- Every other shed package (`internal/shedcli`, `internal/shedrun`, `internal/shedtransient`, `internal/shedbuild`, `internal/battenshed`, `internal/landingshed` and the rest):
  outside the entry's touch path, and `internal/battenshed` and `internal/landingshed` are other `test-cut` entries' work.
- `internal/testkit/shedfake/` and `internal/testkit/shedcheckkit/`: shared kits other packages read; the cut uses them as they are.
- `docs/benchmarks/test-redundancy.md`: a measurement report, left as it is.
- Any change of what a producer, recipe row, step, verb or the driver does.

## Decisions

### D1 — The six packages are cut, each on its own

Each package is cut by the method of D2 to D6, judged on its own rules, and may be handed to its own subagent.
`internal/sheddriver` already asks pure functions in `internal/sheddriver/driverules.go` for its loop decisions, and `internal/shedrecipe` builds rows from told inputs;
both need few or no rule moves and are cut mainly by folding.
Rationale: the entry's touch path names all six, and no other `test-cut` entry names any of them.

### D2 — A rule a test proves only through a flow moves into a pure function of its own package

A decision a test today reaches only by driving a producer call, a step, a verb or the driver loop through fakes, a temp-dir status file or git
moves into an unexported pure function in the same package, with one `tier0` table test.
The function takes a fact struct the package declares, which the caller fills from what it read,
and returns a decision value of the package's own type; the caller keeps its reads and effects and acts on that value.
A read that today runs only on some branches, or after an effect of the same call, keeps its branch and its order:
the decision is split into ordered stages, each a pure function over the facts read before it,
and the caller makes each read and effect between stages in the order the merge base makes them.
Each stage counts as a moved function of its own, with its own `tier0` table test.
A fact carries its read's error as a value, and a stage consults it only on the branch that reads it today.
In `shedadapters` this holds for the Bouncer's settle path:
the `LiveRed` and `Bounces` seam calls, the previous round's decision and ledger reads,
and the escalation-record read after the continue is retired at the hard cap stay on their current branches.
A rule whose branches cannot be staged so gets no row and keeps the test that proves it today, which D5 does not delete.
A row builds the package's own fact struct, never another module's output, as `PATTERN-test-stand-ins` admits for a module's own state.
A rule whose decision already sits in a pure function only gains rows.
Bound: a moved function makes no gate, verify-tree, git or file call
and carries no duration literal or `MS`/`Ms` constant out of a file that `cmd/lym/daemonwakeups_test.go`'s wait-file list names,
so no guard that watches its source file by name loses sight of a call, literal or constant it scans for.
A moved rule goes into a new production file of its package,
and a ratchet-listed file it shrinks, such as `internal/shedadapters/bouncer.go` or `internal/sheddriver/drive.go`, has its entry in `cmd/lym/filelength_test.go` lowered to its new length,
or removed once the file is within the 1000-line cap, as that test demands.
The families the exploration found, which the plan judges rule by rule:

- `shedadapters`: the Bouncer's escalation cause, decision-finding, soft- and hard-cap and stalemate rules;
  its settle, clear and re-entry branch; the judge verdict mapping; the Burler half, Webster and MultiLLM outcome mappings.
- `loomshed`: the dependency-await park, merge, resume and stuck choice; the PR-rework round and generation choice;
  the busy-implementer guard of Darn-Write, Webster and Weaver; the red-first verdict per label, record and exit code.
- `shedengine`: the next row and state for an outcome (on-done, on-stuck, budget boundary, awaiting, exempt, reroute cap);
  goto admission; the resume mapping from a halted state.
- `shedverbs`: the step envelope's kind, refusal, busy and transient mapping;
  the waiter's stop judgement (snapshot, loop exit evidence, unmarked exit cause).
- `sheddriver`: each `TestGoDriver_Settle` case whose outcome `sheddriver.decideDrive` or one of its fact functions decides becomes a row of the existing pure function that decides it, in `internal/sheddriver/driverules.go`:
  `sheddriver.decideDrive` for the settle action, `sheddriver.repairCount` for the repair-count cases,
  and `sheddriver.lastRestepAt` for the last re-step, with rows that a re-step made for the run's next driver sets no date and that the newest counted record wins.
  The wake-restart decision, now inline in the driver's facts step in `internal/sheddriver/drive.go`, moves into a pure function in a new production file of `internal/sheddriver`, staged as D2 says:
  a counted stop whose completed-wake stamp is at least `wakeRestartGap` past `sheddriver.lastRestepAt` restarts the repair count, and a failing stamp read leaves the count.
  The `CompletedWake` read stays in the facts step, on its branch where the repair count is above 0,
  and the function takes the count, the stamp, whether one was found, the read's error and the last re-step.
  Its `tier0` table holds the no-stamp, eleven-minute, five-minute, second-crash and failing-read cases of `TestGoDriver_Settle`.
- `shedrecipe`: none; its construction rules are already reached without a flow (D5).

Rationale: the fabric method; a table row is the cheapest home for a rule, and a production change is made only where a rule has no other home.

### D3 — One shared rig per package

Each package's helpers fold into one rig file set:
`internal/shedengine/testsupport_test.go`, `internal/shedverbs/testsupport_test.go`, `internal/shedrecipe/fixture_test.go` and `internal/loomshed/fixture_test.go` grow into it;
`shedadapters` takes `internal/shedadapters/bouncer_fixture_test.go` as its Bouncer rig and one file for the fixture writers and archive assertions now cloned across files;
`sheddriver` gets one rig for the envelope, status and stop builders now built separately by its drive, stop-identity, settle and landing-rerun tests.
`loomshed`'s git test files share one scratch-repo builder in place of the init and config lines each repeats.
Bound: a rig folds the standing fakes, `internal/testkit/shedfake/` included, and adds no new kind of stand-in.
Rationale: one rig per package replaces the per-file rebuilds of the same producer, status or envelope.

### D4 — A few broad flows per package drive the public surface

Each package gets a few flow tests that prove its reads, decisions and effects wire together, through what it exports or the producer and verb interfaces it implements:

- `shedadapters`, `tier0`: a Bouncer flow over its rig, one round from review to clear and one through escalation to a settle;
  one producer flow per adapter kind (Burler half, Webster, Weaver, MultiLLM, command) as one table,
  holding as a row the MultiLLM ordering guard the header of `internal/loomshed/planwrite_test.go` points at.
- `loomshed`, `tier0`: one table over the write rows (Discussion-Write, Plan-Write, Darn-Write, record rows) driving each producer call to done and to stuck;
  a dependency-await flow; a raddle flow.
  At least one kept plan gate flow builds its index through `planglyph`'s slotted index,
  so the package's entry in `cmd/lym/treesitterlink_integration_test.go`'s allowed links stays true.
  `tier1`: one verify gate flow over a scratch repo, replacing `TestVerifyGate_Scenario` and `TestVerifyGate_RoundScenario`,
  one table for the clean gate,
  and one red-first table holding only the cases that need real git, the hold that runs nothing until a commit or the record lands, the final on the held tree, and the two diff cases that read the changed paths from the merge base, a prose-only diff that passes and a code-beside-prose diff that runs the check;
  the per-label verdict, record and exit-code cases move to D2's `tier0` rows.
- `shedrecipe`, `tier0`: `internal/shedrecipe/conformance_test.go`'s sweep over every registry name becomes the one construction table,
  holding the construction failures, unknown keys, relative paths and nil seams the per-row tests now each assert;
  the gate vocabulary tests fold into one table.
- `shedengine`, `tier0`: a run flow over a linear and a branching chain through done, stuck, reroute, pause, resume and goto.
  `tier1`: the three takeover tests D5 keeps, over one shared real hub,
  with `TestOriginParentRunStatus_ReadsTheTakeover` and `TestUpstreamRunUnfinished` folded into them as rows;
  one replay-finalize flow.
- `shedverbs`, `tier0`: one table over `run`, `step`, `status`, `pause` and `goto` against a seeded status file,
  its envelope assertions in `internal/shedverbs/step_test.go`;
  one loop flow over the loop fixture; one waiter flow over its world, which holds the driver-beat case D5 keeps.
  `tier1`: the loop's process-tree tests as one table, and `TestLoopIntegration_ArmingRefusalStopsAsBootstrap` as the one flow over a built `lym` and a real hub (D5).
- `sheddriver`, `tier0`: one loop flow table over its rig through a re-step, a tackler call, an arbiter call, a hand-back, a network-failure wait under its wait record, a pause hold, and a hand-over to a newer build with a failed successor spawn among its rows,
  asserting the seam calls in order, the hand-over's notice, lock release and spawn order,
  the settle records the loop appends and what the hand-back leaves on disk,
  with one row per optional group or closure on `Deps` that the driver wires today, `Wait` excepted, the nil `CommitRecords` included,
  left nil and pinning the stop meeting the later rows unchanged, as `PATTERN-shed-driver` states.

A flow asserts outcomes the package exports, records or writes, never an unexported field.
Rationale: the fabric method; one flow per shape of use proves the wiring that the rows of D2 leave out.

### D5 — What the cut deletes and keeps

Deleted:

- A narrow test whose rule a row of D2 or a flow of D4 covers.
- An assertion that re-checks a lower package's own answer: `internal/lock`'s locking, `internal/state`'s codec,
  the plan, parts and raddle parsers' findings, `internal/shuttleengine`'s usage reading;
  the shed decision over that answer stays tested, through the real lower package or as a row over the package's own fact struct.
- A test that pins the static wording of a prompt, notice, refusal or stencil; an assertion on a value Go fills into the text moves to a row or flow.
- A test that exists for one past finding, unless its case broke before and no kept test catches its break, in which case it becomes a row.
- Every helper, wrapper, export-for-test and fixture file nothing reads after the cut.
- A case of a moved rule past one row per branch, unless it broke before or guards a record or run state.

Kept:

- The seam and allowlist enforcement tests of each package, `internal/shedrecipe/coverage_guard_test.go` and `internal/shedrecipe/seam_enforcement_test.go` among them.
- The failed-write tests under a file size limit, which guard a record against corruption:
  `internal/shedadapters/circling_linux_test.go`, `internal/sheddriver/tacklerrecords_linux_test.go` and `internal/shedverbs/steprecord_linux_test.go`.
- `TestRun_ExternalWriteSurvivesPersist`, `TestTakeOverRun_KeepsTheStatusFileBytes` and `TestRun_CommitStatusRunsOutsideTheStateWriteLock` in `internal/shedengine`, which guard the status file and a self-deadlock.
- `TestRejectedRecordsPush_ReadsTheTakeover` and `TestReturnToPreviousTransition` in `internal/shedengine`, which `pattern/PATTERN-run-fsm.md` names as the holders of its rules;
  tests folded into them become their rows.
- The step envelope checks in `internal/shedverbs/step_test.go` and `internal/shedverbs/steprecord_test.go`, which `pattern/PATTERN-shed-driver.md` names as their enforcers:
  the full envelope's closed key set stays in the first and the short ones' in the second.
- `TestLoopIntegration_ArmingRefusalStopsAsBootstrap` in `internal/shedverbs`, the one test that proves an arming refusal through a built `lym`.
- The loop process-tree cases of `internal/shedverbs/loop_unix_integration_test.go`: a child tree dying with its loop, a panic killing the in-flight step tree, a signalled child staying recorded, the keeper waiting through a signal, process exits marked.
  They guard leaked processes and run state, which no lower tier proves; D4 folds them into one table.
- The waiter's driver-beat case in `internal/shedverbs/loopwait_test.go`, which `dobby-pass-wave-followup-a0c69b` will extend; it moves into D4's waiter flow.

A test carrying `//testtiming:keep` is judged like any other; its marker goes with it when it goes.
Rationale: the entry's method, and the test-economy rule that a case gets its own test only when it broke before or guards something critical.

### D6 — No package grows costlier

No package's cost baseline is raised: each package's `tier1` git calls and processes after the cut are at most its figures before,
and a package that holds no `tier1` test after the cut states 0 `tier1` git calls and processes after, with that reason, in place of a row;
and a CPU time the gate finds past its allowance is fixed by trimming the flows, never by a raise.
A `tier1` test is kept or added only where its real module spawns, per `PATTERN-test-speed`;
a rule a `tier1` test proves that a row can hold moves to `tier0`.
Rationale: `shedengine` and `loomshed` carry the six packages' git cost, and the cut must lower it, never trade it for new tests.

### D7 — The change description states each package's figures before and after

For each of the six packages the change description gives, before and after:
the test lines (`wc -l` over the package's `*_test.go`), the count of top-level test functions other than `TestMain`,
and the `tier1` git calls and processes from `lym gate report --slug test-cut-shed`'s `package_costs` for that package.
The before figures are measured on the unchanged packages: the lines and counts at the merge base,
and the costs from a whole-package `tier1` gate call over the six packages that the run makes before its first change to them.
Right after that call the run writes each package's before row, its `tier1` git calls, processes and measured time, beside its test lines and top-level test count, into the run's record file `_lym/landing/test-cut-figures.md` (new),
before any card that changes the six packages runs, since `package_costs` keeps only each package's newest row per tier;
the run's own record commit carries the file.
The `Describe` writer copies those rows into the change description.
The before call and the after figures' call, the run's own last whole-package `tier1` call over them, run with `lym gate test --no-carry`,
so a tier whose last green run covers the unchanged tree still runs;
a package the Go test cache answers stays unmeasured even so, which the measured-time rule below catches.
A cost figure counts only when its row's measured time is later than the start of the call it comes from,
which shows the call ran the package's tests rather than a cached result.
Pinned in `internal/gatecli/report.go`, which sets a row's `measured` to its tier run record's start,
and `internal/gatecli/counters.go`, which leaves a package the test cache answered unmeasured,
so `internal/gatecli/ratchet.go` writes no cost for it into the record;
a carried tier's record, built in `internal/gatecli/run.go`, holds no costs.
A package whose before call left no row measured after that call's start
states the newest `tier1` row of `lym gate report` without `--slug` measured before the run's first change to the six packages,
with that row's measured time and host, and D6 judges it against that row.
Rationale: the entry's done-when; `PATTERN-test-speed` states a cheaper-test aim in its counts, never in seconds.

### D8 — Text that names a removed test follows the cut

A comment, `doc.go` paragraph or `pattern/*.md` background that names a test, helper or fixture file the cut removes
is updated to name what replaced it, or drops the name.
A background's edit changes no PATTERN entry line.
Rationale: a name left pointing at a deleted test misleads the next reader.

### Added after Discussion (parent, 2026-12-19): Deletion goes by the redundancy report, one card per package

Decision: The plan gives the deletion of narrow tests one card per package, working from the list that go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package> prints, and never one card per test. The planner writes cards only for the new broad flows and the core rows; the coder deletes every listed test whose rule a kept row or flow holds, and the report run after the cut is the proof that no deleted test was the only holder of a rule.

Rationale: The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.

### Added after Discussion (parent, 2026-12-19): The redundancy report runs per task with tier tags into its own scratch file

Decision: Every redundancy run of this task is go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package>[,./<package>...] -out .scratch/test-redundancy-<task slug>.md, with tier2 added to the tags when a measured package holds tier2 tests. It replaces the integration,tmux spelling in this record's earlier entries. The file is not committed; the plan names the stderr line 'redundancy: <pkg> (<n> tests)' and the report's candidate list as the evidence.

Rationale: With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.

### Added after Discussion (parent, 2026-12-19): Shedengine tier1 rows share a hub only when they touch their own pair alone

Decision: D4's shedengine tier1 bullet: the rows that touch only their own pair share one hub: the diverged-pair rows of TestRejectedRecordsPush_ReadsTheTakeover, the folded TestUpstreamRunUnfinished rows and the subtests of TestReturnToPreviousTransition that touch no prime records. Each row that moves the prime's records keeps a hub of its own: the primeAhead rows, the folded TestOriginParentRunStatus case and TestTakeOverRun_KeepsTheStatusFileBytes, which commits and pushes the prime's records. TestReplayFinalizeCheck stays one flow whose rows each build their own hub, since every row commits the same endedRun entry and asserts the hub-wide Pull mutations. The tests D4 names keep their names and fold as D4 says, and D6's cap on tier1 git calls and processes still holds.

Rationale: Rows whose asserted state keys on the one prime cannot share it; resetting the prime between rows is untested and would add code to save a few hubs, while D6's cap still bounds the cost.

## Constraints

- Discussion-time snapshot at base `1775c4d8e`, 2026-12-19, for scale; D7's measurements are the figures the change states:

  | Package | Test lines | Top-level tests, `TestMain` excluded | `tier1` git calls | `tier1` processes |
  |---|---|---|---|---|
  | `shedadapters` | 18051 | 191 | 0 | 2 |
  | `loomshed` | 12046 | 97 | 837 | 837 |
  | `shedrecipe` | 9696 | 120 | 16 | 16 |
  | `shedengine` | 9289 | 169 | 3034 | 3034 |
  | `shedverbs` | 8034 | 98 | 182 | 195 |
  | `sheddriver` | 5602 | 40 | 0 | 1 |

  Lines and tests from `wc -l` and `grep '^func Test'` over each package's `*_test.go`;
  costs from the latest `tier1` row of `lym gate report`'s `package_costs`, whose run is of unknown source.
- The cut rests on the families of D2 and the rules of D5, not on the redundancy report.
- `PATTERN-test-speed`: every test opens with its `tiergate.Require`; a flow sits at the lowest tier its real modules run in.
- `PATTERN-test-only-code`: a pure function moved by D2 is called by production; an export-for-test nothing calls after the cut goes (D5).
- `PATTERN-file-length`: a new production file stays within 1000 lines; a ratchet-listed file does not grow, and its entry follows it down (D2).
- `PATTERN-shed-driver` and `PATTERN-shed-recipe-registry`: a rule move keeps the verbs in `shedverbs`, the loop in `sheddriver` and the one `shedrecipe` map.

## Auto-mode assumptions

- D1, D2, D3 and D6 were auto-picks; the question ledger gives each.
- No cap test guards against the tests regrowing; `test-growth-guard` owns that.

## Open risks

- `test-cut-dobby-batten` deletes `internal/battenshed` tests that re-check `internal/shedengine`'s state legality once the lower package's test confirms the rule.
  This cut keeps that rule in a row or flow (D5), but may rename or fold the test the peer names; whichever run lands second checks the name it relies on.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-2-review.md; fixer report: _lym/reviews/discussion/round-2-fixer-report.md.
  - d7-before-cost-rows-not-kept (class design, severity MEDIUM, open in rounds 1, 2)
  - godriver-settle-effect-and-nil-group-tests (class design, severity MEDIUM, open in rounds 1, 2)
  - red-first-verdict-two-tiers (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Discussion-Review -->

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - cancelled-state-read-gate-unheld (class design, severity MEDIUM, open in rounds 1)
  - shedadapters-rule-tables-skip-branches (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: each of `shedadapters`, `loomshed`, `shedrecipe`, `shedengine`, `shedverbs` and `sheddriver` has fewer test lines than at the merge base and no more top-level tests, and every gate passes.
- D2: each rule moved into a pure function has one `tier0` table test whose rows reach each branch of the rule once,
  plus a row for each deleted case that broke before or guards a record or run state,
  each row building the package's own fact struct; the caller calls the function, and the flows of D4 pass over it.
- Review: D2 — no change of behaviour; the diff of each moved rule's production code only extracts the decision and calls it,
  no seam call, file read or write runs on another branch or in another order than at the merge base,
  checked on the hard-cap retire path and on the replay of a round whose escalation record exists,
  the rule sits in a new file and makes no gate, verify-tree, git or file call,
  no duration literal or `MS`/`Ms` constant leaves a file `cmd/lym/daemonwakeups_test.go`'s wait-file list names,
  and each shrunk ratchet-listed file's entry in `cmd/lym/filelength_test.go` is lowered to its new length, or removed once the file is within the cap.
- Review: D3 — each package's helpers sit in one rig file set, no test file declares its own copy of a rig helper, and no new kind of stand-in appears in the diff.
- D4: the flows listed in D4 exist at their tiers and pass, each asserting exported outcomes, records or written files;
  the tree-sitter link guard of `cmd/lym/treesitterlink_integration_test.go` passes with `internal/loomshed` still listed;
  the `sheddriver` flow holds rows for the wait record, the pause hold and the hand-over order, and a nil row per optional group or closure on `Deps` that the driver wires, `Wait` excepted and `CommitRecords` included.
- Review: D5 — for each deleted test, the change description's per-package list names the row or flow now holding its rule,
  or names it as a wording pin, a lower package's own answer, or a past finding with no kept break, or a case past its rule's branch rows.
- D5: the tests and cases D5 keeps remain and pass, the two `internal/shedengine` tests under the names `pattern/PATTERN-run-fsm.md` gives,
  and the step envelope's closed key sets in the two `internal/shedverbs` files `pattern/PATTERN-shed-driver.md` names.
- D6: no `lym gate baseline raise` is made for the six packages, and each package's `tier1` git calls and processes in D7's after figures are at most its before figures.
- Review: D7 — the change description holds, per package, test lines, top-level tests other than `TestMain`, `tier1` git calls and `tier1` processes before and after,
  each cost with the measured time of the row it comes from and, for a fallback row, its host, as D7 says,
  or a 0 after figure with its reason for a package left with no `tier1` test, as D6 says.
- Review: D8 — no comment, `doc.go` or `pattern/*.md` background names a test, helper or fixture the diff removes.

## Notes for the plan writer

- In each package the rig card precedes its rule-move, flow and fold cards; `shedadapters`, the largest, splits by its families over several cards.
- D7's before costs need a whole-package `tier1` gate call before the first card that changes the six packages,
  and the card that makes it writes the before rows into `_lym/landing/test-cut-figures.md` (new) as D7 says.
