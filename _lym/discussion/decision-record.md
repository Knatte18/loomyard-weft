## Goal

loomcli parent push flows split in parallel, owed-tip and failed-push rules to runpusher, hub-tested rules to loomcore

Takes: TestParentPush_FlowOverOneHub (parentpush_integration_test.go:326-741, thirteen serial steps and a table loop over one parentFixture) and TestLocalLanding_FlowOverOneHub (landlocally_integration_test.go:120-517) over newRunsFixture's four-pair runs template; the owed-tip decision in parentAheadByOwed and parentPushState (internal/loomcli/landingparentpush.go:18-58, whose pure core today is fabriccore.OnlyTips) and the record selection in parentFailedPushWayForward (landingparentpush.go:60-87), called from landingdeps.go:198-205; for D6's moves, withRiskBudget in riskbudget.go, the bug-label check over entryLabels at decision.go:1089-1096, darnTreeScope in darnwiring.go:106-142 and documentSubject's path classification in subjects.go:54. Of D1 it builds only what D11 asks of each task: its tier1 call with D1's command, overlap rule and load rule, each flow it writes at most 6 s alone, and its traced git process count; D1's package figures are ts-loomcli-families'. Of D2 it builds the step rule over the two flows, with the fourth critical effect kind, ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin, a named step. Of D6 it builds only the moves to internal/loomcore and the cut of the hub steps whose rules move, in riskbudget_integration_test.go, entrylabels_integration_test.go, darntreescope_integration_test.go and subjects_integration_test.go; every other step and the fold into families are ts-loomcli-families'.
Delivers: TestParentPush_FlowOverOneHub split into parallel flows, each at most 6 s alone, sharing no push backoff, without the steps D5 cuts and with every step D5 names as staying; TestLocalLanding_FlowOverOneHub under D2; pure functions in internal/runpusher for the owed-tip decision and the failed-push record selection with tier0 rows, called by landingparentpush.go; pure functions in internal/loomcore, standard library only, for the recipe's risk budget from config, the per-call classification of entry labels and of darn's tree scope, and the subjects reads' path classification, each with tier0 rows and called by the loomcli code it came from; its git process count and its D10 update.
Exports: runpusher's owed-tip and failed-push record selection functions, called in production by parentPushState and parentFailedPushWayForward in internal/loomcli/landingparentpush.go; loomcore's risk budget, entry label, tree scope and subject path functions, called in production by withRiskBudget (riskbudget.go), the scope-closed refusal in decision.go, darnTreeScope (darnwiring.go) and documentSubject (subjects.go), all in this part.

## Scope

The part changes these packages:

- internal/loomcli (about 380 changed lines)
- internal/runpusher (about 200 changed lines)
- internal/loomcore (about 440 changed lines)
- docs/research (about 25 changed lines)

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

## Acceptance criteria

- D1, D4, D5, D6: every top-level tier1 test above 6 s in the task's own tier1 call under D1's command, or task 3's package calls,
  is run alone with `-run`, and its stated time there is at most 6 s.
- D2, D3, D4, D5: a reviewer finds, for each phase the fourteen queue and index-row tests held, a kept step in a queue flow, the `internal/landingshed` tier0 row that holds its rule, or its place in D4's accepted loss;
  and each of D2's four critical effect kinds is a named step of a kept flow.
- D3: each extracted function has tier0 table rows in its owning package, no new tier0 test fakes a seam another module fills, and the code it came from calls it.
- D5: the parent push flows and the local landing flow pass at tier1, and each step D5 names as staying is a step of one of them.
- Review: D10, each task's change updates the study's preamble outcome and its `docs/research/README.md` entry with what it acted on and its figures.
- Review: D11, each task's change description names which of D1 to D10 it carries.
