---
format: 5
approved: true
language: go
---

# Plan: cut the tests of internal/gatecli and internal/reportengine

Cut the tests of `internal/gatecli` and `internal/reportengine` to table tests of pure rules and a few broad flows, following the fabric engine's cut.
`internal/gatecli` gets one shared rig, moves the two non-farm share rules only a `tier1` step proves into `internal/gatecore`,
folds its narrow `tier0` tests into one table per concern, makes its narrow `tier1` tests steps of the kept flows, cuts the flows to the steps no row can prove,
and deletes what D5 names, working from the redundancy run.
`internal/reportengine` only folds: one shared history builder, one table per concern, and D5's deletions; its production files do not change.
The first card records each package's before figures before its own change, and the last card records the after figures, for the change description.

## Card Index

1 — gatecli-rig — record D7's before figures, then move gatecli's hub builders, seeders, config writers and runners into the rig files
2 — tier-share-rules — move the dotnet shared-type and filtered-share rules into gatecore with a tier0 table
3 — scope-flow-steps — drop the scope flow steps whose rules tier0 rows hold
4 — cli-target-tables — fold the CLI refusal tests into one table and the target tests into one file
5 — reader-tables — fold the TRX and JUnit reader tests into a reader table and the VSTest invocation test into the counter table
6 — budget-green-flows — cut the package-budget and green tier1 tests to their wiring
7 — red-first-flow — drop the red-first flow cases the judging tables hold
8 — narrow-tier1-steps — move the narrow gatecli tier1 tests into the kept flows as steps or one table
9 — farm-tier0-tables — fold the placement tests and the listener tests into two tables
10 — farm-tier1-flows — add the TestFarmBar rows, merge the peer-link flows, cut a scripted row and widen TestFarmPair
11 — gatecli-deletions — delete gatecli's remaining narrow tests from the redundancy run
12 — reportengine-rig — give reportengine's rig one shared history builder and every run builder
13 — reportengine-tables — fold reportengine's Compute, cost, fixer, decoder and read-count tests into tables
14 — reportengine-deletions — cut reportengine's render wording pins and a duplicate timing row, then record D7's after figures

## Shared Decisions

### Decision: test counts only fall

- **Decision:** No card raises `internal/gatecli`'s or `internal/reportengine`'s test count above the merge base's, counted as `internal/testreach` counts it.
  A count is the top-level test functions plus every literal `Run` call, a table's loop once.
  For `internal/gatecli`: card 1 moves code and keeps the count; cards 2, 3, 6 and 7 remove steps, rows or checks and add none;
  card 4 lowers it by six, card 5 by seven, card 8 by two, card 9 by eighteen, card 10 by three net (one merge added, four subtests taken), card 11 by seven.
  For `internal/reportengine`: card 12 keeps it, card 13 lowers it by twenty-five, card 14 removes a row and adds none.
  `internal/gatecore` rises by two, `TestDecideFilteredShare` and its loop, under the baseline raise card 2 runs, as D2 allows.
- **Rationale:** D1's acceptance asks each package for no more tests than the merge base and `internal/gatecli` for fewer, and the gate fails a package that grows its count.
- **Applies to:** every card

### Decision: test lines only fall

- **Decision:** After the last card, `internal/gatecli`'s `*_test.go` files hold fewer lines than at the merge base (25301 at `ee8554667`),
  and `internal/reportengine`'s hold no more than at the merge base (6294 there).
  Each card has a ceiling on its net change of its package's test lines.
  `internal/gatecli`, cards that cut: 3 at most -20, 6 at most -15, 7 at most -10, 8 at most -30, 10 at most -20, 11 at most -120.
  `internal/gatecli`, cards that add: 1 at most +40 (`rig_test.go`'s header and `requireSlotsFree`), 4 at most +20 (the `TestCallRefusals` row struct),
  5 at most +20 (the `boundary` field), 9 at most +20 (its two tables); card 2 changes no `gatecli` test line.
  `internal/reportengine`: 12 at most +10, 13 at most +20, 14 at most -30.
  A card that cannot meet its ceiling states why in its commit message.
  No ceiling is met by dropping a test or a check its card keeps.
  Card 14 compares both packages' totals with the bar, and asks the parent when one is missed.
- **Rationale:** D1's acceptance asks that neither package gain test lines and that `internal/gatecli` lose some.
  The ceilings are estimates from the sizes of the tests each card touches.
- **Applies to:** every card

### Decision: one Compute table test

- **Decision:** The tests that check what `Compute` reports become one table, `TestCompute`, whose rows each name their world and check;
  the read-count tests of the runs, landings and timing reports, those that drive `Compute` included, are a separate test, `TestReportReads`.
- **Rationale:** the parent's added decision: D4 asks for one `Compute` test per report, and a table keeps every world as a row.
- **Applies to:** card 13

### Decision: the gateLoadRefusal way forward is a rule

- **Decision:** `TestGateLoadRefusal_NamesTheStepAndTheWayForward` stays, although D5 names it as a wording pin:
  which way forward `gateLoadRefusal` picks per step is a rule, not wording.
- **Rationale:** the parent's added decision: the branch choice is behaviour only this test holds.
- **Applies to:** card 11

### Decision: what each kept test proves

- **Decision:** A `tier1` test or step goes only when a `tier0` row holds its decision and a kept step walks its path through `gatecli`;
  a test that proves a read, a record, a process or a refusal path through a real hub stays, cut to those checks.
  Every `//lym:only` marker on a kept or merged test names the keys it had, and a step moves only into a test with the same keys and skips no wider than its own.
- **Rationale:** D2, D4 and D5.
- **Applies to:** cards 2, 3, 6, 7, 8, 10, 11

### Decision: two narrow tier1 tests stay top-level

- **Decision:** `TestGateTest_CheckoutRootMovesTheBuildAndTierDirs` and `TestGate_ARefusedTenterStartRunsNothing` stay as they are, a departure from D4's rule that a narrow `tier1` test becomes a step of a kept flow or goes.
  Each sets process env with `t.Setenv`, which panics under a test that called `t.Parallel`; every kept flow calls `t.Parallel`, and no row holds their rules.
- **Rationale:** D4's step rule conflicts with the test framework's bar on process env in a parallel test; dropping the tests would leave their rules untested, against D5's kept-critical rule.
- **Applies to:** card 8

### Decision: order against farm-keep-runs-on-septim

- **Decision:** The plan has no dependency on `farm-keep-runs-on-septim`. When it lands first, its `tier0` farm-first row becomes a row of card 9's placement table,
  and its `tier1` farm-kit test is judged like any other `gatecli` test, keeping its `//lym:only` keys and skips; whichever run lands second resolves the conflicts.
- **Rationale:** the parent's added decision on the open risk.
- **Applies to:** cards 1, 9, 10, 11

### Decision: the tier0 budget

- **Decision:** The cards that create or widen a `tier0` test estimate under 0.1 s for card 2, 0.01 s for card 4, 0.05 s for card 5, 0.1 s for card 9, 0.01 s for card 10 and 0.05 s for card 13:
  about 0.32 s together, within the 60 s plan budget.
- **Rationale:** the hub's plan tier0 budget.
- **Applies to:** cards 2, 4, 5, 9, 10, 13
