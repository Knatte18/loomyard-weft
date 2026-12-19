---
format: 5
approved: false
language: go
---

# Plan: cut the shed packages' tests to rule tables and broad flows

Cut the tests of `internal/shedadapters`, `internal/loomshed`, `internal/shedrecipe`, `internal/shedengine`, `internal/shedverbs` and `internal/sheddriver`
to table tests of pure rules and a few broad flows, as the fabric engine's cut did.
Each package gets one rig, its rules that tests reach only through a flow move into staged pure functions with one `tier0` table each,
a few broad flows prove the wiring, and one cut card per package deletes the narrow tests those cover, by the redundancy report.
The first card records each package's before figures and the last its after figures, into `_lym/landing/test-cut-figures.md`.

## Card Index

1 — measure-before — record each package's before test lines, top-level tests and tier1 costs
2 — sheddriver-rig — gather sheddriver's envelope, status and stop builders into one rig file
3 — sheddriver-wake-rule — move the wake-restart decision into a pure function and give the settle cases their rule rows
4 — sheddriver-loop-flow — reshape TestGoDriver_Settle into the loop flow table with a nil row per optional Deps group
5 — sheddriver-cut — delete sheddriver's covered narrow tests by the redundancy report
6 — shedrecipe-rig — gather shedrecipe's shared helpers into fixture_test.go
7 — shedrecipe-construction-table — turn the registry sweep into the one construction table
8 — shedrecipe-gate-table — fold the gate vocabulary tests into one table
9 — shedrecipe-cut — delete shedrecipe's covered narrow tests by the redundancy report
10 — shedengine-rig — gather shedengine's fakes, seeds and builders into testsupport_test.go
11 — shedengine-outcome-rule — move the next row and state for an outcome into a pure function
12 — shedengine-resume-rule — move the resume mapping from a halted state into pure functions
13 — shedengine-goto-rows — give goto admission its table
14 — shedengine-run-flow — add the run flow over a linear and a branching chain
15 — shedengine-hub-flows — share one hub across the own-pair rows of the kept takeover tests and fold two tests into them
16 — shedengine-cut — delete shedengine's covered narrow tests by the redundancy report
17 — shedverbs-rig — gather shedverbs' helpers, loop fixture and waiter world into testsupport_test.go
18 — shedverbs-step-rules — move the step envelope's kind, busy and transient mapping into pure functions
19 — shedverbs-waiter-rules — move the waiter's exit judgement into a pure function and give the snapshot judgement its table
20 — shedverbs-verb-flow — add the verb flow over run, step, status, pause and goto
21 — shedverbs-loop-flows — widen the loop flow and add the waiter flow with the driver-beat case
22 — shedverbs-process-tree — fold the loop's process-tree tests into one tier1 table
23 — shedverbs-cut — delete shedverbs' covered narrow tests by the redundancy report
24 — loomshed-rig — gather loomshed's helpers into fixture_test.go with one scratch-repo builder
25 — loomshed-await-rule — move the dependency-await choice into a staged pure function
26 — loomshed-rework-rule — move the PR-rework round choice into a pure function
27 — loomshed-implementer-rule — move the busy-implementer decision into a pure function
28 — loomshed-redfirst-rules — move the red-first verdict per label, record and exit code into pure functions
29 — loomshed-write-flows — add the write-row table, the dependency-await flow and the raddle flow
30 — loomshed-gate-flows — replace the tier1 gate tests with one verify flow, one clean table and one red-first git table
31 — loomshed-cut — delete loomshed's covered narrow tests by the redundancy report
32 — shedadapters-rig — gather shedadapters' round-file writers and Bouncer builders into the rig files
33 — shedadapters-cap-rules — move the Bouncer's escalation cause, soft-cap and hard-cap rules into staged pure functions
34 — shedadapters-decision-rules — move the Bouncer's decision-finding routing into staged pure functions
35 — shedadapters-entry-rules — move the Bouncer's entry branch and judge mapping into staged pure functions
36 — shedadapters-producer-rules — move the Burler half, Webster and MultiLLM outcome mappings into pure functions
37 — shedadapters-flows — add the Bouncer flow and the producer flow table
38 — shedadapters-cut — delete shedadapters' covered narrow tests by the redundancy report
39 — measure-after — record each package's after figures and hold them to their before figures

## Shared Decisions

### Decision: card order per package

- **Decision:** Each package runs its rig card, then its rule-move cards, then its flow cards, then its cut card.
  The packages run smallest first, so the method settles on `internal/sheddriver` before it meets `internal/shedadapters`.
  Card 1 measures before any card changes the six packages, and card 39 measures after every cut card.
- **Rationale:** the decision record's notes for the plan writer; D7's before rows must precede the first change, since `package_costs` keeps only each package's newest row per tier.
- **Applies to:** all cards

### Decision: deletion by the redundancy report

- **Decision:** The planned cards create the rigs, the rule tables and the flows, and fold only the tests D4 or D5 names into a table, since those are kept cases.
  Every other deletion is the package's one cut card's: it deletes each test the redundancy report lists whose rule a kept row or flow holds, and each test D5 deletes, never one card per test.
  Every redundancy run of this task is `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package> -out .scratch/test-redundancy-test-cut-shed.md`,
  with `tier2` added to the tags only for a measured package that holds `tier2` tests, which none of the six does.
  The report file is not committed, and `-out` keeps the run off `docs/benchmarks/test-redundancy.md`, which the scope leaves as it is.
  The run before the cut decides: a test goes by the report only when that run marks it removable, since only the removable set may go together, and any other candidate is judged on its own.
  The evidence a cut card quotes in the figures file is each run's stderr line `redundancy: <pkg> (<n> tests)` and the report's candidate list, from the run before the cut and the run after it;
  the card copies the first run's before it deletes, since the second splices over the package's section, and the second proves no kept test became uncovered.
  The cut rests on D2's families and D5's rules: a test the report lists that holds a rule no kept test holds stays, and a test D5 deletes goes whether listed or not,
  but a case past its rule's branch rows or a past finding whose case broke before or guards a record or run state becomes a row instead.
  Each cut card ends with a `tier1` gate call over its package and holds it to its before figures (D6).
- **Rationale:** the two `Added after Discussion` entries of the decision record, the second of which replaces the earlier `integration,tmux` spelling.
- **Applies to:** cards 5, 9, 16, 23, 31, 38

### Decision: staged rule functions

- **Decision:** A rule move puts an unexported decide function, its fact struct and its step or arm type into a new production file of its package, with one `tier0` table test.
  Where reads interleave with the decision, the fact struct carries each read made so far with a flag that it ran, and a read's error as a value;
  the decide function answers either the next read or the ending, and the caller asks, makes that read or effect, records it and asks again.
  Every read, seam call and write keeps the branch and the order it has at the merge base, which the cards name for the hard-cap retire path and the replay of a round whose escalation record exists.
  A moved function makes no gate, verify-tree, git or file call, and no duration literal or `MS` or `Ms` constant leaves a file on `cmd/lym/daemonwakeups_test.go`'s wait-file list.
  A row builds the package's own fact struct, never another module's output.
- **Rationale:** D2; one staged function per caller keeps each a single table while holding each read on its branch.
- **Applies to:** cards 3, 11, 12, 18, 19, 25, 26, 27, 28, 33, 34, 35, 36

### Decision: rules judged without a move

- **Decision:** These rules of D2's families get no move.
  `internal/shedrecipe` has none, as D2 says.
  Goto admission's `gotoAdmitted` and the waiter's `judgeSnapshot` are already pure and gain tables only (cards 13 and 19).
  The Bouncer's stalemate rule walks earlier rounds' records one by one and cannot be staged ahead of those reads, so `TestBouncer_Stalemate` and `TestBouncer_CarriedFindingDeferredAgain` keep proving it.
  `settleDecisionContinue`'s three branches stay inline and `TestBouncer_DecisionEscalation` keeps proving them.
  The Bouncer's re-entry over an unchanged subject, `reenterUnchanged`, and the settled-generation check of `settledGeneration` and `standsAsRecorded` are short read chains, each read gating the next;
  they stay inline, `TestBouncer_Reentry` keeps proving the re-entry, and `TestBouncer_Flow`'s clear on re-entry passes over both.
  `BurlerFixProducer.errorExit`'s two sentinel errors are a mapping the producer flow reaches.
  Darn-Write has no busy-implementer guard: `darnWrite.Call` reads no implementer, so the guard family is the one `implementerGuard` that Webster and Weaver share.
  The loop's status-file read branch in `stepUntilStop` is no part of the envelope mapping and keeps its tests.
  The step verb's refusals before any step are single conditions over flags, and `TestLoop_RefusalsBeforeAnyStep` keeps proving them.
- **Rationale:** D2's rule that a rule whose branches cannot be staged keeps the test that proves it.
- **Applies to:** cards 13, 18, 19, 27, 34, 35, 36, 38

### Decision: shared hubs in shedengine's tier1 tests

- **Decision:** Shedengine's `tier1` rows follow the decision record's `Added after Discussion` entry on them: a row shares a hub only when it touches its own pair alone, each adding its own pair with a slug of its own.
  Each row that moves the prime's records, `TestTakeOverRun_KeepsTheStatusFileBytes`, and each row of `TestReplayFinalizeCheck` keeps a hub of its own.
  The own-pair rows share one hub per top-level test, `TestRejectedRecordsPush_ReadsTheTakeover`'s and `TestReturnToPreviousTransition`'s, and run in sequence within it.
  `TestReplayRefusesAnUnsuppliedCodec` stays apart, since it unsets a process-global seam.
- **Rationale:** the entry, and D6. A writable hub cannot outlive the test that builds it:
  `hubforge.CopyHub` registers its teardown on the building test's `tb`, and `hubforge.SharedHub` (`internal/hubforge/template.go:659`) serves read-only tests alone.
  So the two tests' own-pair rows take one hub each; a hub across both would need a new kit, which D3's bound and the scope's exclusion of the test kits rule out.
- **Applies to:** card 15

### Decision: rigs of external test packages

- **Decision:** The tests of `shedengine_test`, `loomshed_test` and `shedrecipe_test` cannot reach their package's internal rig without a test-only export;
  their helpers stay in the file that holds them, which is that test package's rig.
- **Rationale:** D3's bound that a rig adds no new kind of stand-in; the cut removes test-only exports nothing reads (D5) and adds none.
- **Applies to:** cards 6, 10, 15, 24

### Decision: the cut's goal per package

- **Decision:** Each package ends with fewer test lines than at the merge base, no more top-level tests other than `TestMain`, and `tier1` git calls and processes at most its before figures.
  The planned cards add and fold top-level tests; the cut card deletes at least the net it is handed, and its line budget carries the line cut.

  | Package | Lines before | Line budget | Tests before | Net tests the planned cards add | Cut card |
  |---|---|---|---|---|---|
  | `sheddriver` | 5602 | 4800 | 40 | +1 | 5 |
  | `shedrecipe` | 9696 | 8500 | 120 | −13 | 9 |
  | `shedengine` | 9289 | 8000 | 169 | +3 | 16 |
  | `shedverbs` | 8034 | 7000 | 98 | +2 | 23 |
  | `loomshed` | 12046 | 10500 | 97 | +4 | 31 |
  | `shedadapters` | 18051 | 15000 | 191 | +13 | 38 |

  Each cut card names the tests it keeps whatever the report says: D5's kept tests, the seam and allowlist tests, the failed-write tests under a file size limit, and the new tables and flows.
  Each cut card holds its package to the before figures before it ends; a package card 39 still finds past one goes to a follow-up card inserted after it, never to `lym gate baseline raise`.
- **Rationale:** D1, D6 and the acceptance criteria; the line budgets sit below the merge base by more than the tables and flows the planned cards add.
- **Applies to:** cards 5, 9, 16, 23, 31, 38, 39

### Decision: the plan's tier0 budget

- **Decision:** The new and widened `tier0` tests add about 16 seconds to one `tier0` run, inside the 60-second budget:
  card 3 0.1, card 4 0.5, card 7 2, card 8 0.3, card 11 0.1, card 12 0.1, card 13 0.05, card 14 1, card 18 0.1, card 19 0.1, card 20 1, card 21 1.5,
  card 25 0.1, card 26 0.05, card 27 0.05, card 28 0.1, card 29 3.5, card 33 0.3, card 34 0.2, card 35 0.3, card 36 0.3, card 37 3.5.
  The tests the cut cards delete take back more than that.
- **Rationale:** the hub's plan tier0 budget.
- **Applies to:** the cards named

### Decision: the file-length ratchet

- **Decision:** A card that shrinks a ratchet-listed file lowers its entry in `cmd/lym/filelength_test.go`'s `fileLengthRatchet` to the file's new `wc -l`:
  card 3 for `internal/sheddriver/drive.go`, and cards 33 and 35 for `internal/shedadapters/bouncer.go`.
  Both files stay above the 1000-line cap, so their entries stay.
- **Rationale:** D2 and `PATTERN-file-length`.
- **Applies to:** cards 3, 33, 35
