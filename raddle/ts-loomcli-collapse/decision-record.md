# Decision record — ts-loomcli-collapse

## Goal

`internal/loomcli`'s tests take the shape the fabric redesign gave `internal/fabricengine`:
a few broad flows over shared, prebuilt rigs at tier1 and tier2,
and every decision tested at tier0 in the package that owns it.
The package's tier1 and tier2 times land below the operator's 15 s and 30 s targets with room, at the figures D1 sets.

## Scope

In:

- Every top-level tier1 and tier2 test of `internal/loomcli`, grouped as D4 to D6 and D9 say.
- Pure decision functions extracted from `internal/loomcli`, `internal/landingshed` and `internal/runpusher` production code
  into the package that owns the decision, with tier0 table rows there (D3).
- The rig: registered run templates, prebuilt hubs and the per-binary stencil cache in `internal/loomcli`'s test support (D7).
- A builder-call cap over `internal/loomcli`'s tests (D8).
- The study's preamble and index entry (D10).

Out:

- `internal/loomcli`'s tier0 tests, except where a decision moves out with its rows.
- Fabric verbs' own git process counts, the lever the study names under all of this; that belongs to fabric.
- Whether a verb should leave a `lym loom pusher` behind in a hub with no run.
- `internal/gatecli` and `cmd/lym`.

## Decisions

### D1 — Package figures and the longest-test bound

The change measures and states `internal/loomcli`'s tier1 and tier2 package time on go's `ok` line,
with `lym gate test --wait --no-carry --host local --tier <n> ./internal/loomcli -- -count=1 -v`, three calls per tier.
Each call states the 1-minute load average at its start.
A call counts only when no other gate run of this hub overlaps its span.
`lym gate status` lists the hub's held gate slots with their holders, and is read at the call's start and at its end;
a slot another run holds at either read overlaps the call.
A tier run record is written only once its run ends (`internal/gatecli/run.go:866`),
so a run that started and ended between the two reads shows only in the tier run records `lym gate report` reads,
from the board's gate run directory, whose `start` and `end` are compared with the call's.
An overlapped call is made again.
A gate run of another hub on the machine is in neither, and the stated load average is the only sign of it,
so a call whose load is above the machine's core count, as `nproc` states it, is made again.
The overlap and load rules hold for every timed call this record prescribes, the `-run` alone calls included;
the traced call below counts git processes, which neither overlap nor load changes, and is exempt.
The median must be at most 12 s at tier1 and at most 25 s at tier2.

Every top-level tier1 test whose `--- PASS` line in those calls reads above 6 s is run alone,
with `-run '^<Test>$'` added to the same command, and must take at most 6 s on its `--- PASS` line there.
A flow over that bound splits into parallel flows, each over its own template copy.
A flow's alone figure holds the build of every template it is the first to copy, as D6 states,
so a split over copies of one registration leaves that build on one of the split flows;
a split flow still above 6 s alone splits instead into flows over registrations of their own,
each holding only the runs its own steps land.
Every top-level tier1 test that never calls `t.Parallel` is read from the `--- PASS` lines of the same calls,
and one above 1 s there is run alone the same way, for D6's serial bounds.

One more tier1 call runs with `GIT_TRACE2_EVENT` set to a directory, as the study's B02 call did,
and states the git processes the package starts before and after the change.

Rationale: a package's wall time is bounded below by the summed time of its serial top-level tests,
plus every parallel test's setup before `t.Parallel`, plus the longest parallel test's run after its release,
since go runs each top-level test up to its `t.Parallel` in turn and releases the paused ones only after the last serial one returns;
and the study's figures rose by up to 2.4 times beside another gate run, so a figure means something only alone.
The git process count is the evidence that the cut reached the path the study blames, since the time alone cannot show it.

### D2 — What stays a flow step, what moves to tier0, what goes

Each step of a tier1 or tier2 flow in `internal/loomcli` is judged by one rule:

- A step whose value is a decision (which run leads, which member is left out, which bisection step follows,
  whether a push is refused) goes from the flow, and its rule is held by a tier0 row in the owning package, per D3.
- A step stays only when it proves a git effect, a seam's wiring over real paths, or a record's write,
  that no other kept step of the package already proves.
- Each critical effect kind keeps one real-git step, even when every rule that reaches it is at tier0:
  a guard tripping during a gate so that nothing moves, a landing lost and landed again,
  a landing held back from a push behind origin, and a restore that would lose a file.
  Other cases of the same kind go, their rules at tier0.

Rationale: this is PATTERN-test-speed's "few broad tests, none redundant", applied per step as the fabric redesign applied it per action kind.

### D3 — Decisions move to tier0 as pure functions over the owner's own facts

A rule that a cut step held, or that D6 moves out of a hub test, and that no tier0 row holds today is extracted from the code that reads and acts,
into a pure function from the owning package's own fact types to a result, with tier0 table rows beside it:

- queued Finalize and landing rules go to `internal/landingshed`;
- parent push and owed-tip rules go to `internal/runpusher`;
- the `lym loom` verbs' own rules go to `internal/loomcore`, which imports only the standard library and does no I/O.

No new tier0 test fakes a seam another module fills in production (PATTERN-test-stand-ins).
A function already pure and already tested at tier0 in `internal/loomcli` stays where it is.

Bound: the extraction changes no behaviour.
Each extracted function is called by the code it came from, and the kept flows of D4 to D6 run that caller;
a branch that only a cut step took runs only in the function's tier0 rows.

Rationale: `internal/landingshed`'s seams are filled by `internal/loomcli` and fabric, so a new fake of one is a forbidden stand-in.
A rule over plain facts needs no stand-in, as `internal/fabriccore` showed.

### D4 — Queued Finalize: four flows

The twelve `TestFinalizeQueue_*` tests and the two `TestFinalize_IndexRow*` tests become four flows,
each split further only as D1's bound requires:

- **A run that lands alone**: a lone landing under the lock with its gate record and squash,
  a no-squash trailer merge, a landed commit the parent dropped, landed again,
  and a queue entry left in place when its removal fails.
- **A batch**: a chain gate landing three runs with their own commits, a member that conflicts with the chain,
  a parent moved during the gate and rebuilt on, and a parent lock released during the gate, which moves nothing.
- **A failed batch that bisects**: a failed third run whose first two land, a culprit sent to its fixer,
  and a gate leaving a file the restore refuses, stuck with its marker kept.
- **An index row**: a PR-trail landing, a hand landing, and a resume after another run landed that leaves the row byte-identical.

Each flow copies a registered run template that holds every run its steps land, one registration per flow start state,
and adds no run through fabric while it runs.
The queue hub's stencils come from the per-binary cache of D7, never from a reconcile per hub.

Every other phase of the fourteen tests goes under D2.
Its rule is held by an existing `internal/landingshed` tier0 row, or by one D3 adds.
The rules found with no tier0 row, which D3 extracts:
the give-up after repeated rebuilds over a moving parent, the prune that waits for a dead leader's landings,
the ledger skip when pushes are skipped, and the held, rewritten and dropped classification of a landed run's outcome.
The queue directory that is a file is an I/O failure with no decision to extract.

Accepted loss: the proof over real git of each leave-out cause, of each bisection stop, of each guard case beyond the one kept,
of the flaky batch gate, of the rules D3 extracts above, and of the queue directory that is a file, which no test then holds.

Rationale: the study's rank 3; the steps kept are the git effects no tier0 test can show and one step per critical effect kind.

### D5 — Parent push and local landing

`TestParentPush_FlowOverOneHub` and `TestLocalLanding_FlowOverOneHub` keep the steps D2 keeps,
over the shared four-pair runs template and the pairs their steps add.
`TestParentPush_FlowOverOneHub` splits into parallel flows until each meets D1's bound.
The split flows share no push backoff: `internal/hostwait/hostwait.go`'s `HostOf` returns no host for a local path, a file URL or a loopback host,
and an empty host never waits, so each test's local origin waits on nothing.
The owed-tip decision and the record selection in the failed-push way forward move to `internal/runpusher` with tier0 rows, per D3.

Steps go whose decision `internal/runpusher`'s parent-push decision table holds and whose git effect another kept step shows:
the run owned elsewhere, the dropped landing under a newer one, and the beam parent held back.
Every step whose effect no other test shows stays: the held landings released when origin answers,
the reset that waits out a dirty file and a held lock, the beam member pushed through the beam's own target,
the hand-overs, the done writes, the push lock wait, the owed chain, the restore of a detached task worktree,
and `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin`, a landing whose done write failed and that is not pushed over an origin moved ahead,
the step that holds D2's kind of a landing held back from a push behind origin.
Accepted loss: the real-git proof of the wiring of the cut steps' decisions.

Rationale: folding three parent push tests into one flow took hub copies out but made one serial chain of steps the package's longest test.

### D6 — The other tier1 groups: one broad test per family

The remaining tier1 tests fold into one broad test per family, each split only as D1's bound requires,
each over one hub copy where its steps can share one:
wiring seams that read config or records, records written to the records repository,
decision, peer and project reads, git history reads, await and parked rows, hub events and notices, the pusher, and the lint verbs.
A family whose steps need hubs of different shapes keeps one test per shape.
The fold cuts only the hub steps whose rules move to `internal/loomcore` below, under D3's extraction and bound;
every other step is kept.
Rules still tested only through a hub move to `internal/loomcore` per D3:
the risk budget a recipe takes from config, the per-call classification of entry labels and of darn's tree scope,
and the path classification of the subjects reads.

A step that sets a process environment variable with `t.Setenv` stays out of its family's parallel broad test
and stays a serial top-level test of its own,
since `t.Setenv` panics in a test that called `t.Parallel` or whose ancestor did.
Serial steps over one hub shape may share one serial test and one hub copy, as long as that test stays within its bound.
The files that hold such steps are
`hubevents_integration_test.go`, `notifystamp_integration_test.go`, `prreview_mail_integration_test.go`,
`pusher_integration_test.go`, `prepush_skip_integration_test.go`,
`discussionrecord_integration_test.go`, `arrasrecord_integration_test.go`,
`entrylabels_integration_test.go`, `commitstatus_integration_test.go` and `stencilpins_integration_test.go`;
each step joins the family its effect belongs to.
No serial top-level test, each of these included, runs longer than 1 s alone, measured as D1 says.
The serial top-level tier1 tests' summed `--- PASS` time in D1's calls is at most 6 s,
half of D1's 12 s beside D1's 6 s flow bound;
a serial parent over parallel rows counts its longest row, since its own line omits them.
The set holds every top-level tier1 test that never calls `t.Parallel`,
`TestLoomVerbs_StaleStampReconcilesBeforeACirclingVerbLoads` included, though it sets no environment variable.
A test's `--- PASS` line holds its setup before `t.Parallel`, the build of every template it is the first to copy,
the build of the binary's shared bare repositories when it runs the binary's first template build,
and any wait on another test's build of a template it copies,
since go adds the time before `t.Parallel` to the test's duration (go1.26.8 `src/testing/testing.go`, `func (t *T) Parallel`)
and `internal/hubforge` builds a registration's template inside its first caller (`internal/hubforge/template.go`, `templateFor`).
The pre-Parallel setups of the other parallel tests run before the parallel tests are released and fall in neither bound,
so D1's measured package figure, not the two bounds, holds the 12 s.
At `ba53a2d4d`, without the serial test D4 cuts, the longest reads 0.90 s and the sum 3.85 s, as Constraints states.
A task whose serial test reads above 1 s alone states its figure and raises that test's bound, keeping the sum within 6 s.

Rationale: the study counts 85 hub copies and 4,501 git processes in these tests, about 12 s of the package with the landing flows gone,
so D1's tier1 figure cannot be met from the landing flows alone.

### D7 — The rig

Every hub a tier1 or tier2 test uses is a copy of a registered `internal/hubforge` template.
Outside D4's queue flows, a test adds a pair only for a step whose effect needs a pair the template lacks.
The package keeps as few registrations as its flows' distinct start states need,
since each registration is built once per binary whether one test copies it or many.
A flow D1 splits over registrations of its own has one start state per split flow.
Every tier1 and tier2 hub that needs stencils takes them from the per-binary cache in `internal/loomcli/hubfixture_helper_test.go`;
the queue hub's per-hub `stencilkit.Seed` call, and every other tier1 or tier2 hub's own `stencilkit.SeedInto` call, is what this replaces.
A test that builds no hub, such as `stencilpins_integration_test.go` over a temp directory, keeps its own seed.

Rationale: the study counts 3,912 git processes building templates outside any test, and the queue tests reconcile the stencil registry each on their own.

### D8 — A cap on builder calls

A tier0 test in `internal/loomcli` counts the package's test-file call sites into `internal/hubforge` and `internal/gitkit`, as `internal/fabricengine/builderbudget_test.go` does,
and fails above a cap set to the count the change leaves.

Bound: it counts call sites, not calls at run time, so a loop over one site and a helper that many tests call each count once;
review holds those, and D1's git process count shows their cost.

Rationale: since the 2026-12-07 cuts the package gained 9 tier1 tests and 21 builder calls; a cap stops that regrowth.

### D9 — tier2

The four tier2 tests stay, each under D2's step rule, and are measured as D1 says.

Rationale: each needs a live tmux server and holds no decision a lower tier lacks.

### D10 — The study's preamble and index entry

Each task of D11 updates the outcome in the preamble of `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` and its entry in `docs/research/README.md`,
over the text on its parent branch, to record what it acted on of ranks 3 and 5, with the figures it measured.
The status stays as the parent branch has it, and the rest of the report is left as it was.

Rationale: PATTERN-research-preamble asks every change that acts on a study to update its preamble and index entry.

### D11 — The split into three tasks

This Sketch splits into three tasks the operator makes, in this order, each depending on the one before:

1. Queued Finalize and the index row: D4, with D3's `internal/landingshed` extractions and D7's templates for them.
2. Parent push and local landing: D5, with D3's `internal/runpusher` extractions.
3. The other groups, the rig and the cap: D6, the rest of D7, D8 and D9, and the package figures of D1.

Each task holds D1's 6 s bound for the flows it writes:
it makes D1's tier1 package call once, with D1's command, overlap rule and load rule,
reads the `--- PASS` line of every flow it writes, and runs each above 6 s alone with `-run` as D1 says.
Each task states the git processes its own cut removes as D1 measures them, and makes its own D10 update.

Rationale: each task's change stays reviewable on its own, the first carries most of the saving,
and all three edit the same test support files, so they run in order, not side by side.

## Constraints

- **What `internal/landingshed`'s tests prove today.**
  Its queue and batch rules are tier0 pure functions over plain facts:
  join order, lead and alone decisions, each leave-out cause, chain facts, batch gate verdicts, bisection and the step after it.
  Its Finalize flow tests drive standing fakes of its seats, merger and verify gate.
  None of its tests runs a queued Finalize over real git; `TestFinalize_OverRealHub` runs a non-queued Finalize over a real hub.
  Read from `internal/landingshed/finalize_queue_test.go`, `finalize_batch_test.go`, `finalize_join_test.go`, `finalize_gate_test.go` and `finalize_integration_test.go`.
- **`internal/runpusher`'s `TestDecideParentPush`** is a tier0 table over the parent push decision:
  the newest unblocked tip, a landing origin holds, a run owned elsewhere, a beam parent held back, a landing commit removed from the parent.
- **Before figures.** The study measured 31.5 and 32.6 s at tier1 and 46.5 s at tier2, alone, at `549548d92`.
  `ba53a2d4d` acted on ranks 2 and 5 since; no call has measured the package alone after it.
- **Serial tier1 times at `ba53a2d4d`.** One tier1 call with D1's command, its `-run` selecting the twelve serial top-level tests
  that stay after D4 cuts `TestFinalizeQueue_AFlakyBatchGateLandsTheBatchWithNoFlakySection`, the package's thirteenth,
  started 2026-12-10 10:35:48Z at a load of 11.86 on 12 cores,
  with no slot held at its start or end and no other run record in its span.
  Go runs serial top-level tests one at a time, and the call selected no parallel test, so each ran alone.
  `--- PASS` times: `TestHubEvents_WritingVerbsRecordOneEventEach` 0.90 s, `TestDecisionAdd_ArrasRunTakesTheRecordSeedPath` 0.58 s,
  `TestPusherDeps_BoardPushCommitsTheBoardWrite` 0.57 s, `TestNoticeSeams_StampTheNoticesTheyPost` 0.45 s,
  `TestPRReviewGateFailureMail` 0.39 s, `TestNewPrePushCheckSkip` 0.31 s,
  `TestLoomVerbs_StaleStampReconcilesBeforeACirclingVerbLoads` 0.26 s, `TestSeedDiscussedRecord_Real` 0.12 s,
  `TestApproveDiscussion_Real` 0.05 s, `TestEntryLabels_ReadsTheRunsBoardEntryAtEachCall` 0.03 s,
  `TestSeedAndCommitBootstrap_PinsStencilsOnTheFirstSeedOnly` 0.02 s,
  and `TestWiredCommitStatus_FinishedRunEntry` 0.00 s over parallel rows whose longest reads 0.17 s.
  The sum is 3.85 s with that row; the package's `ok` line read 3.905 s.

## Auto-mode assumptions

- D1's targets, the 12 s and 25 s figures and the 6 s bound, and D6's 6 s serial sum are this writer's reading of "with room".
- The motif's split is a recommendation the operator acts on; no run creates a task.

## Open risks

- The machine ran at a load of 11 to 36 through the study and 28.9 at this writer's call; D1's figures may take several attempts to find calls no other gate run overlaps.
- With D4's accepted loss, a regression in how `lym loom` wires a leave-out cause or bisection stop shows only at a landing.
- D1's load rule may turn away most calls, since the machine's load ran above its core count through the study.

## Acceptance criteria

- D1: the change states the median tier1 and tier2 package time of three calls each with no overlapping gate run, with the load of each call, at most 12 s and 25 s.
- D1, D4, D5, D6: every top-level tier1 test above 6 s in the task's own tier1 call under D1's command, or task 3's package calls,
  is run alone with `-run`, and its stated time there is at most 6 s.
- D1, D3, D4, D5, D6, D7, D11: each task states the git processes one traced tier1 call starts, before and after its change, from `GIT_TRACE2_EVENT` traces.
- D2, D3, D4, D5: a reviewer finds, for each phase the fourteen queue and index-row tests held, a kept step in a queue flow, the `internal/landingshed` tier0 row that holds its rule, or its place in D4's accepted loss;
  and each of D2's four critical effect kinds is a named step of a kept flow.
- D3: each extracted function has tier0 table rows in its owning package, no new tier0 test fakes a seam another module fills, and the code it came from calls it.
- D4: the queue flows pass at tier1, each over a copy of its own registered template and adding no run while it runs: the lone landing, the batch, the failed batch that bisects, and the index row.
- D5: the parent push flows and the local landing flow pass at tier1, and each step D5 names as staying is a step of one of them.
- D6: the remaining tier1 tests are one broad test per family or hub shape, beside the serial `t.Setenv` tests D6 keeps apart, and the rules D6 names have tier0 rows in `internal/loomcore`;
  each serial top-level tier1 test's `--- PASS` time in D1's calls, or alone when it reads above 1 s there,
  is at most 1 s or the bound D6 lets it raise;
  their sum in D1's calls is at most 6 s, a serial parent counting its longest row, and the change states each time and the sum.
- D7: every tier1 and tier2 hub in the package is a copy of a registered template, and no tier1 or tier2 hub is seeded with stencils outside the per-binary cache.
- D8: a tier0 test fails when the package's test files hold more builder call sites than its cap.
- D9: the four tier2 tests pass and their package time is stated under D1.
- Review: D10, each task's change updates the study's preamble outcome and its `docs/research/README.md` entry with what it acted on and its figures.
- Review: D11, each task's change description names which of D1 to D10 it carries.
