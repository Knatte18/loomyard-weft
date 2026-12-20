# Decision record — test-cut-dobby-batten

## Goal

Cut the test code of `internal/dobbyengine`, `internal/battencli` and `internal/battenshed` the way the fabric engine's tests were cut:
rules a test reaches only by driving a whole pass, verb or loop move into pure functions with table tests,
each package gets one shared rig and a few broad flows,
and the narrow tests the rows and flows cover are deleted.
The operator set no percentage: cut what the method allows.
No rule is left untested, and production behaviour does not change.

## Scope

In:

- Test files of the three packages: delete, fold, merge into tables, move between tiers.
- Production files of the three packages, only to split a decision out of side-effecting code into a pure function its old call site calls (D1), and to make the loop's fresh-start lock wait a field (D9), with no change of behaviour.
- Test-support files local to the three packages; a helper nothing uses after the cut is deleted.
- The preamble outcome of `docs/research/no-fake-other-modules.md` and its entry in `docs/research/README.md` (D8).
- Comments in the three packages, and test citations in background files under `pattern/`, that name a deleted or renamed test: each is pointed at the row or flow that now holds the rule.
  No PATTERN entry line changes.

Out: any other package's tests or production code, `internal/beamcli`, `internal/shedverbs`, `internal/testkit` kits and `internal/battenrecipe` included; peer entries own them.

## Decisions

### D1 — Rules move into pure functions inside their own package

Each rule a test today proves only by driving a whole pass, verb or loop through seams moves into an unexported pure function in the same package,
over values of types the package declares; the old call site reads, calls the function and acts.
Each such function gets a table-driven `tier0` test, and a rule already pure gets no new test.
The ground for testing an unexported function directly is the board entry's method:
it moves each rule into a pure function with a table test, in the package or a core package beside it;
each table holds the many cases of one rule as rows, and a kept flow asserts the wiring, never a row's outcome again (D3).
A rule whose input is another module's error or record takes a package-declared kind or value that the call site maps the real input to, so no row hand-builds another module's output;
the mapping itself is proven by a kept flow over the real module.
Starting candidates, which the plan confirms against the code:

- `internal/dobbyengine`: knock-off chase precedence and chase wait, stop and pause stall classification, run-stall thresholds, the start decisions behind the start pass (refusal and backoff, account admission, task limit, plan-ahead, fast lane), the once-per-episode and cadence rules of run notices, wait reminders and report flushes, leftover and tidy kept-pair choices, intake and triage per-level conclusions, and the loop's choice of lock wait.
- `internal/battencli`: the beam fork parent choice, the beam land blocker judgement split from its hub read, the catch-up classification of fetch and layout failures, and the dobby slot, drive and park classifications split from their lock and mtime reads.
  Also the rules of `TestBattenRun_RefusesWhileAPauseCoversTheSlug` (`pausehold_test.go:35`), `TestPreDriveCheck` (`predrive_test.go:54`), the continue-pass and resume-parked tests (`continue_pass_test.go:34`, `:182`), `TestBattenPreStep_RefusalKinds` (`step_test.go:76`) and the window reopen test (`reopen_window_test.go:100`),
  each split from its seam reads like the slot and park classifications.
- `internal/battenshed`: the binary and resume re-step decisions, the awaiting arm (approval once, reapprove hint, refused resume), the done wait and its grace, stop-hold eligibility per episode, the respawn cap call site, and the create and teardown retry and cancel classification.

Rationale: the entry allows the package or a core package beside it, and neither `internal/dobbyengine` nor `internal/battenshed` makes a git call, so a core package buys no tier.

### D2 — One shared rig per package

Each package's test support collapses into one rig per tier:

- `internal/dobbyengine` and `internal/battenshed`: `rig_test.go` (new), holding every harness and fake a kept test needs, with per-flow options instead of one struct per file.
  dobbyengine's `export_test.go` stays as the rig's export to its external test package, and the external relay flow keeps its own creel fake.
- `internal/battencli`: `internal/battencli/flowrig_integration_test.go` stays the `tier1` rig and takes in the outliers (the bare-shape copies of createflow, passgate, landpull and the review teardown test, beamflow's local board seeding and dobbyflow's own helpers).
  A `tier0` `rig_test.go` (new) holds the receiver fake the D7 guards and D3's wiring test build on, and beside it only what those tests need.

Rationale: the entry and `762fdbfba` ask for one rig per package; a `tier0` test cannot depend on a file of spawning hub helpers, so battencli's guards get a `tier0` rig of their own.

### D3 — A few broad flows per package

- `internal/dobbyengine`, over its pass and loop entry points: a pass flow (plan pass, starts, notices, reminders); the stall chain to knock-off; the operator-step halt through the real run relay; a loop flow (lock and wakeups, re-exec, catch-up, anchor move, worktree gone); a daily-jobs flow (archive tag expiry, Bolt squash, cache trim, leftover teardown, done-run clear); an intake and triage flow.
- `internal/battenshed`, over the inner run and its producers: an inner-run flow from spawn through running, halted, awaiting and done; a failure flow (spawn, status read and seam errors, cancellation, respawn cap); a notices flow; the land, teardown, create and seed-child producers each as one table over their outcomes.
- `internal/battencli`: the `tier1` flow files stay its flows, cut per D5.
  Its `tier0` tests keep only pure table tests, the D7 guards and one wiring test over the `tier0` rig,
  with one case per rule D1 moves out of a wired `tier0` test, asserting that `battenCLI` calls the function and acts on its answer;
  no `tier1` flow reaches `preDriveCheck` or the window reopen.

A new case of a covered family becomes a row or a step of its family's flow, never a new top-level test.
Rationale: the method of `42172d7c2`; the flows prove that reads, decisions and actions wire together, and the D1 rows prove each rule.

### D4 — Tests take the lowest tier their real modules run in

`internal/dobbyengine/stallchain_test.go` and `internal/dobbyengine/knockoff_relay_test.go` start no process and no git, so their flows become `tier0`, and the package holds no `tier1` test after the cut.
The child-process test of `internal/battenshed/seamchild_linux_test.go` stays `tier1`: it re-runs the record write under a file-size limit, which no `tier0` test can reach, and it guards record cleanup.
`internal/battencli/deploy_integration_test.go` stays `tier1` as one table.

### D5 — battencli's tier1 flows lose the subtests a row or a lower package covers

- A beamflow subtest that only asserts the result of an already pure judge (fork precondition, member hold refusal, beam land refusal, non-prime refusal) goes; one subtest per wiring path stays.
- catchupflow's empty-object table, which copies a hub per row, becomes D1 rows over failure kinds plus one hub case per kind mapping.
- dobbyflow's slot, park and run-row classifications become D1 rows; the flow keeps one read of each kind over the hub.
- Teardown, readopt and runshed steps that re-check a `fabricengine` or `pairteardown` rule (archive failure, refused branch deletion, restore from the archive tag, bench pair before task pair) keep only the assertion that battencli wired the call and acted on its result.
- The refusal from the wrong worktree is asserted in one flow, not in both pairflow and createflow.
- A flow shares one hub copy across its steps wherever a step does not need a fresh one.

Rationale: these subtests make most of the package's `tier1` git calls while proving rules owned elsewhere or already in a row.

### D6 — Which narrow tests go

A narrow test is deleted when one of these holds, and its plan card names which:

- a D1 row or a kept flow covers its behaviour;
- it re-checks a rule a lower package owns and tests: `internal/stopclass` cells, `internal/runfsm` verdicts, `internal/shedengine` state legality, `internal/autonomyengine` lines, `internal/fabricengine`, `internal/fabriccore`, `internal/fabriclayout` and `internal/pairteardown` effects, after the card confirms the lower package's test;
- it pins the wording of a notice, help text or prompt;
- it pins a refusal that a kept row or flow also reaches;
- it pins one past case that guards nothing critical in the sense of the test-economy rule.

A kept test that reaches a refusal asserts its message, way forward included, as `PATTERN-refusal-way-forward` requires.
A past case that guards something critical, a break that lands wrong code, loses data or corrupts a record or run state, survives as a row or a flow step, not as its own test.
A `//testtiming:keep` marker stays only on a surviving test whose reason still holds.

### D7 — Guard tests stay

`TestNoBareGoStatement` in `internal/battencli/gostatement_enforcement_test.go`, `TestWire_EverySeamFilled` in `internal/battencli/wire_seams_test.go`, `TestBattenDriverDeps` in `internal/battencli/driverdeps_test.go`, and the two `TestToldGeometryInvariant_AllowlistOnly` tests in `internal/dobbyengine/seam_enforcement_test.go` and `internal/battenshed/seam_enforcement_test.go` keep their assertions; only their fixture's home moves per D2.
The other tests in the files that hold them are judged by D6.

Rationale: each guards a rule over the package's whole production code that no row or flow states.

### D8 — No new stand-in; deleted tests take their fakes with them

The cut adds no kind of stand-in that `PATTERN-test-stand-ins` bars: a kept test uses only fakes the package's tests already use, gathered into the D2 rig.
A fake, harness or fixture no test uses after the cut is deleted.
The preamble outcome of `docs/research/no-fake-other-modules.md` and its entry in `docs/research/README.md` say that this cut removed the fakes its deleted tests used.

Bound: the kept `tier0` flows of `internal/dobbyengine` and `internal/battenshed` still use standing fakes, so the inventory's sweep is not finished for these packages.

### D9 — Lock tests wait out only short, test-chosen waits

The loop's wait for its lock on a fresh start becomes a field of `Deps` beside `ReexecLockWait`.
The field's zero value waits `lock.ProbeGrace`, as `ReexecLockWait`'s zero waits ten seconds,
so the one production builder (`internal/beamcli/dobbydeps.go`, out of scope) leaves it unset and behaviour is unchanged; only tests set it.
The loop flow drives both the fresh-start and the re-exec refusal; the waits they wait out are real and short.
The flow also keeps as steps the rules of the `TestRun_LockOwnerAndWakeups` subtests in `internal/dobbyengine/loop_test.go` that hold or wait on a real lock:

- a re-exec takes a lock released during its wait and owes no full pass (today `loop_test.go:462-479`);
- a re-exec whose record another dobby rewrites during the wait posts no notice (today `loop_test.go:439-460`, the one test of the suppress branch of `postRefusedReexec`);
- a record with this pid and no ticks reads as a re-exec, owes a full pass and gains the ticks (today `loop_test.go:517-532`).

Each step holds the lock only for its own run and releases it when the step ends.
A step that releases the lock or rewrites the record does so after a hold of about 100 ms, in place of today's 600 ms hold, 500 ms rewrite sleep and 1 to 3 s waits,
so `Run` has read the record and begun its wait before the release or rewrite lands.
The two release steps set a `ReexecLockWait` of one minute, equal to the deadline of the context the loop harness gives `Run`:
the lock wait polls every 10 ms and returns once the lock frees (`internal/lock/oslock/oslock.go:20`, `:57-69`),
so it costs no more than the hold, and a release that lands late still finds `Run` waiting.
Of these three steps, only the rewrite step waits its `ReexecLockWait` out, since its lock stays held;
a wait a step waits out adds its whole length to the package's run time, so it sets a wait of at most 500 ms.
Each of these steps sets the fresh-start wait below that hold, so a start misread as fresh returns before the release or rewrite:
the two release steps then see a refusal, and the rewrite step asserts that the rewrite landed before `Run` returned.
No hook in `internal/dobbyengine` marks the start of the wait, so a release or rewrite follows a fixed hold,
and a machine that stalls `Run` past that hold can pass a step without reaching its wait.
On the other side, a rewrite that lands after the rewrite step's wait ends leaves `Run` to post the notice, and the step fails,
so that step's slack is its wait minus its hold.
The subtests go once the flow holds their rules.

Rationale: `PATTERN-test-speed` makes a production wait a test would otherwise wait out a struct field.
The re-exec subtests wait test-chosen `ReexecLockWait` values and fixed holds (`loopLockHoldTime`, the 500 ms rewrite sleep), which the cut shortens;
only the fresh-start subtests (`loop_test.go:192`, `:481`) wait a production duration, `lock.ProbeGrace`.
The holds and the rewrite sleep are `time.Sleep` calls and count as the package's `tier0` sleep time;
a lock wait polls in a `select` on a timer, which `PATTERN-test-speed` leaves uncounted (`pattern/PATTERN-test-speed.md:364-368`).

### D10 — The change description states each package's figures before and after

For each of the three packages the change description gives, before and after:

- test lines, the line count of its `_test.go` files, and its top-level test count, counted at the merge base and at the change's tip;
- its `tier1` git calls, from the `git_calls` field of the package's `tier1` row in `lym gate report`'s `package_costs`;
- for `internal/battencli`, the count of hub copies its test files make, counted over the source:
  each call of `copyHub`, `copyRegistered` or `beamHub` (which calls `copyRegistered`, a call not counted again) in its test files,
  a call inside a table loop counted once per row of its table, read at the merge base through `git show` and at the tip.
  The empty-object table in `catchupflow_integration_test.go`, whose one in-loop `copyRegistered` call counts once per row, is the evidence that the count reaches the path D5 changes.
  The count does not move with other tasks' git changes.

The `tier1` before figures are the rows read on 2026-12-19: 0 for dobbyengine and battenshed, 5462 for battencli (neve, 14:49).
The after figure comes from `lym gate report --slug test-cut-dobby-batten`, from a `tier1` run of this change that ran the whole package, since only such a run covers every test.
As evidence that the row's run covered the whole package, the description names the gate command this change's own session ran for that row, a `tier1` call naming the package and no test filter,
and that call's `calls` entry in the same report, the one of this slug whose `start` is the latest before the row's `measured` time, with its `call_id` and test counts;
neither a `calls` entry nor a `package_costs` row records a filter or a command.
dobbyengine, holding no `tier1` test after D4, reports none.
The description names any task that landed on the parent and was merged in between, since `git-reads-in-process` and `loomcli-pair-beam-git-cut` also cut git calls of these flows.

### Added after Discussion (parent, 2026-12-19): Deletion goes by the redundancy report, one card per package

Decision: The plan gives the deletion of narrow tests one card per package, working from the list that go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package> prints, and never one card per test. The planner writes cards only for the new broad flows and the core rows; the coder deletes every listed test whose rule a kept row or flow holds, and the report run after the cut is the proof that no deleted test was the only holder of a rule.

Rationale: The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.

### Added after Discussion (parent, 2026-12-19): The redundancy report runs per task with tier tags into its own scratch file

Decision: Every redundancy run of this task is go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package>[,./<package>...] -out .scratch/test-redundancy-<task slug>.md, with tier2 added to the tags when a measured package holds tier2 tests. It replaces the integration,tmux spelling in this record's earlier entries. The file is not committed; the plan names the stderr line 'redundancy: <pkg> (<n> tests)' and the report's candidate list as the evidence.

Rationale: With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.

### Added after Discussion (parent, 2026-12-19): A wired tier0 test that alone holds a rule moves into the flow or a row

Decision: Card 17 moves the case of each wired tier0 test the redundancy report names as a rule's only holder into TestBattenCLI_ActsOnEachMovedRule or a table row, then deletes the test; no such test stays as a departure from D3.

Rationale: Extending an existing table or flow before keeping or adding a test func is the cut's method and the rule test-growth-guard writes down.

## Constraints

- Production behaviour does not change: a moved rule keeps its inputs and answers, as in `836cd4121`.
- `internal/battenshed/innerrun.go`, `internal/battencli/wire.go` and `internal/battencli/arm.go` are on the ratchet in `cmd/lym/filelength_test.go` and may only shrink; a new production file stays under 1000 lines (`PATTERN-file-length`).
- A D1 function is called by production; a function only tests call lives in a `_test.go` file (`PATTERN-test-only-code`).
- Every test opens with its tier's `tiergate.Require`, and one file's tests name one tier (`PATTERN-test-speed`).

## Auto-mode assumptions

No operator answered; the design's choices are the writer's picks, listed in the support log's question ledger.
One pick sits in no decision: no cap test on top-level tests or fixture calls is added,
since the `test-cut` project's `test-growth-guard` entry adds a gate baseline of each package's top-level test and subtest count, which this cut lowers once it lands.

## Open risks

- Question for the parent: the `test-cut` members treat the stand-in inventory differently.
  This record changes only the study's preamble and index entry, leaving the tables under `docs/research/no-fake-other-modules/` as they are;
  `test-cut-shuttle` edits the rows of the fakes it removes.
  Should every member do one or the other, and should each member rewrite the same preamble line, which later landings merge by hand?
- Question for the parent: `1031baff2`, one of the model commits, added a builder-call cap test.
  This record and `test-cut-shuttle` add none; `test-cut-webster` and `test-cut-board-creel-slack` add one.
  Is the cap part of the method every member follows?
  The project's planned guard is its `test-growth-guard` entry, a gate baseline of each package's test count; the answer is weighed against it.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - card17-covered-battencli-tests-kept (class scope, severity MEDIUM, open in rounds 1)
  - dobby-cut-missing-loosened-check-trailers (class consistency, severity MEDIUM, open in rounds 1)
  - innerrun-stale-doneseen-removal-untested (class scope, severity MEDIUM, open in rounds 1)
  - notice-live-arbiter-tackler-hold-untested (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: each moved rule is a pure function its old call site calls, with a `tier0` table test whose rows carry the cases the deleted tests proved, and no row holds a hand-built error or record of another module; the kept flows pass, showing behaviour unchanged.
- D2: test support of `internal/dobbyengine` and `internal/battenshed` sits in `rig_test.go`, plus dobbyengine's `export_test.go` and the relay flow's creel fake; battencli's sits in its flow rig and its `tier0` `rig_test.go`; no other `_test.go` file of the three declares a harness or fake type, save `internal/battencli/testmain_integration_test.go` and its TestMain seam types such as `pairPushCounter`.
- D3: `internal/dobbyengine` and `internal/battenshed` hold the flows D3 names as `tier0` tests, one per family; their intent is the wiring of reads, decisions and actions.
- D4: the two dobbyengine flows open with the `tier0` `tiergate.Require`; battenshed's child-process test stays `tier1` and passes.
- D5: the per-row count of hub copies D10 defines for `internal/battencli`'s test files falls, and its `tier1` git calls fall below 5462, as the change description states per D10.
- D6 and D7: Review: each deleted test is matched, in its card or the change description, to the row, flow or lower-package test that covers it, or to the D6 clause that lets it go; each kept test that reaches a refusal asserts its message and way forward; the D7 guards keep their assertions.
- D8: Review: no stand-in kind is new to a kept test, and the preamble outcome of `docs/research/no-fake-other-modules.md` and its index entry in `docs/research/README.md` name this cut.
- D9: the loop flow refuses a fresh start and a re-exec while another holder has the lock, each with a short injected wait, and holds the three lock rules D9 keeps as steps;
  the fresh-start wait field's zero value waits `lock.ProbeGrace`, and the production builder leaves it unset;
  no test in `internal/dobbyengine` sets a lock wait above 500 ms that its step waits out, and a step that expects the lock to be taken sets a wait of a minute or less;
  a timed sleep before a lock release or a record rewrite lasts at most 500 ms, and a lock test sleeps for nothing else;
  a refusal step's hold of the lock ends with its step.
  The change description may state the package's sleep seconds from `lym gate report`'s `package_costs` `tier0` row, noted as sampled.
- D10: Review: the change description gives the D10 figures per package, the after `tier1` figures read with `--slug test-cut-dobby-batten`.
- Review: no background file under `pattern/` names a test the change deleted or renamed.
- Every gate passes.

## Notes for the plan writer

- The entry asks for one subagent per package in the plan's batches; the three packages share no test file, so their cards can run side by side.
- Start each package with its D1 moves and their table tests, then the rig and flows, then the deletions, as `836cd4121`, `762fdbfba` and `42172d7c2` did.
- Background files that cite tests of these packages include `pattern/PATTERN-tent-exits.md`, `pattern/PATTERN-bolt-squash.md`, `pattern/PATTERN-owner-machine.md`, `pattern/PATTERN-run-fsm.md` and `pattern/PATTERN-pair-remote.md`.
