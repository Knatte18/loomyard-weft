## Goal

loomcli queued Finalize tests as four flows over registered templates, their rules at tier0 in landingshed

Takes: The fourteen tests in internal/loomcli's finalize_queue_integration_test.go, finalize_queue_batch_test.go, finalize_queue_bisect_test.go and finalize_queue_landing_test.go (2,553 lines, the queueHub helpers included, queueHub embedding parentpush_integration_test.go's parentFixture), and the per-binary stencil cache seedStencilCopies in hubfixture_helper_test.go. This part also builds, for its own flows only, these steps of decisions a later part lists: D2's step rule, applied to each phase of the fourteen tests, with three of D2's four critical effect kinds as named steps of its flows (a guard tripping during a gate so nothing moves, a landing lost and landed again, a restore that would lose a file); D7's rule for the queue hub, one registered internal/hubforge template per flow start state and its stencils from seedStencilCopies, replacing the stencilkit.Seed call at finalize_queue_integration_test.go:67; and D1's 6 s flow bound and traced git process count, made with D1's command, overlap rule and load rule, as D11 asks of each task; and D11's own asks of each task, its D10 update and a change description naming which of D1 to D10 it carries, the D11 review criterion being carried by the later parts since it names D1. Where the four D3 rules sit today: the give-up after repeated rebuilds is the builds loop of leadBatch in internal/landingshed/finalize_batch.go; the prune that waits for a dead leader's landings is the Backstop-then-Prune order of step 1b2a in finalize.go, over internal/landingqueue's Store; the ledger skip is the PushSkipped guard before WriteLedgerLanding in finalize_batch.go; the held, rewritten and dropped classification has no single block, its nearest pure code being decideQueueAction and outcomeFacts in finalize_queue.go, so the run locates it and leaves a function already pure and tested at tier0 where it is, per D3.
Delivers: Four queue flows at tier1 (a run that lands alone, a batch, a failed batch that bisects, an index row), each over a copy of its own registered template, adding no run while it runs, and each at most 6 s alone; pure functions in internal/landingshed for the four D3 rules D4 names, with tier0 table rows, called by the code they came from; the git process count of its own cut; the study's preamble and README entry updated with what it acted on of rank 3 and its figures.
Exports: The landingshed pure functions for the rebuild give-up, the dead-leader prune wait, the ledger skip and the landed outcome classification, each called in production by the landingshed code it came from (leadBatch in finalize_batch.go, step 1b2a in finalize.go, the ledger write in finalize_batch.go, the outcome reader); the queue flows' template registrations are test-only, called by the flows in this part.

## Scope

The part changes these packages:

- internal/loomcli (about 1150 changed lines)
- internal/landingshed (about 480 changed lines)
- docs/research (about 25 changed lines)

## Decisions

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

### D10 — The study's preamble and index entry

Each task of D11 updates the outcome in the preamble of `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` and its entry in `docs/research/README.md`,
over the text on its parent branch, to record what it acted on of ranks 3 and 5, with the figures it measured.
The status stays as the parent branch has it, and the rest of the report is left as it was.

Rationale: PATTERN-research-preamble asks every change that acts on a study to update its preamble and index entry.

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

- With D4's accepted loss, a regression in how `lym loom` wires a leave-out cause or bisection stop shows only at a landing.

## Acceptance criteria

- D3: each extracted function has tier0 table rows in its owning package, no new tier0 test fakes a seam another module fills, and the code it came from calls it.
- D4: the queue flows pass at tier1, each over a copy of its own registered template and adding no run while it runs: the lone landing, the batch, the failed batch that bisects, and the index row.
- Review: D10, each task's change updates the study's preamble outcome and its `docs/research/README.md` entry with what it acted on and its figures.
