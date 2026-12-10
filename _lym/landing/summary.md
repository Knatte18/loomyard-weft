# loomcli tier1 tests as one broad test per family, under a call-site cap

Most of `internal/loomcli`'s tier1 tests outside the landing flows were one top-level test per seam.
Most copied a hub of their own, and many added pairs at run time.
They are now one parallel broad test per family and hub shape.
Most copy a registered hub template and run the old tests' steps in order over that copy;
a step whose writes or start state would clash with the shared copy takes a copy of its own,
and the lint family runs over plain repositories with no hub.
A tier0 test caps the package's test-file call sites into `internal/hubforge` and `internal/gitkit`.

## What changes

- **Families.** Each family is in its own files:
  - wiring seams that read config or records: `wiringfamily_*_test.go`;
  - records written to the records repository: `recordsfamily_*_test.go`;
  - decision, peer and project reads: `readsfamily_*_test.go`;
  - git history reads: `historyfamily_*_test.go`;
  - await and parked rows: `aheadawait_integration_test.go`, `parkedrun_integration_test.go`;
  - the pusher: `pusherfamily_integration_test.go`;
  - the lint verbs: `lintfamily_integration_test.go`.

  A family whose steps need another hub shape, such as a beam hub, a backend anchor or extra pairs, has one test per shape.
  A step whose writes would break a later step runs last, resets what it wrote, or takes a copy of its own.
- **Registrations.** In the tests this change folds into families,
  every pair a test used to add with `hubforge.AddPair` or `AddPairWith` now comes with a `hubforge.Registration` of its family.
  The exceptions are the pawl drain step, whose effect is the child pair's add, and the builds of the registrations themselves.
  The two tier2 driver tests build their registrations through `verbsStubProviderRegistration`,
  whose claude config reads the stub's path from `${env:LYM_SHUTTLE_CLAUDE:-}`, which each test sets.
  Each copies its own template, `loomcli-verbs-driver-bootstrap` and `loomcli-verbs-driver-strand`.
- **Stencils.** The local landing flow, the run autonomy step, the publish step and the tier2 driver bootstrap
  take their stencils from the per-binary cache, `seedStencilCopies`, in place of their own `stencilkit.SeedInto` calls.
  `stencilpins_integration_test.go`, which builds no hub, keeps its own seed.
- **Serial tests.** The tests that set process environment stay serial top-level tests.
  The stale-stamp and entry-label tests now share one test and hub copy,
  and so do the Discussion approve, Motif seed and finished-run entry tests.
- **Builder call cap.** `scankit.RequireFixtureBuilderCap` holds the call-site count that was in `internal/fabricengine/builderbudget_test.go`,
  and both packages now call it.
  `internal/loomcli/builderbudget_test.go` caps the package at 324 call sites, the count this change leaves.
  It counts call sites, not calls at run time, so a loop over one site and a helper many tests call each count once.
- **Docs.** The preamble outcome of `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` and its entry in `docs/research/README.md` record the figures below.

## Steps kept

Every step of the old tests is kept.
The hub steps of the risk budget, darn tree-scope, entry-label and subject-path rules are kept whole,
though those rules already have tier0 rows in `internal/loomcore`.

## Figures

All calls ran `lym gate test --wait --no-carry --host local --tier <n> ./internal/loomcli -- -count=1 -v`, alone on the hub,
with no gate slot held at start or end and no other gate call starting in their span.

| Call | Load at start (12 cores) | Package time |
|---|---|---|
| tier1, 1 | 8.96 | 11.35 s |
| tier1, 2 | 9.48 | 12.06 s |
| tier1, 3 | 9.49 | 11.59 s |
| tier2, 1 | 9.42 | 21.60 s |
| tier2, 2 | 9.49 | 23.94 s |
| tier2, 3 | 9.38 | 22.24 s |

- The tier1 median is 11.59 s and the tier2 median 22.24 s; all four tier2 tests pass in each call.
- The one top-level test above 6 s in a tier1 call, `TestFinalizeQueue_ABatchLandsItsRuns` (6.04 s and 7.98 s), took 3.33 s alone with `-run`.
- Serial tests across the three tier1 calls, each at most 1 s:
  `TestHubEvents_WritingVerbsRecordOneEventEach` 0.60 to 0.63 s, `TestNewPrePushCheckSkip` 0.50 to 0.53 s,
  `TestDecisionAdd_ArrasRunTakesTheRecordSeedPath` 0.38 to 0.43 s,
  `TestRecordsFamily_BoardSkipSeamsStoreSeedAndFinishTheRecords` 0.29 to 0.34 s,
  `TestPusherDeps_BoardPushCommitsTheBoardWrite` 0.29 to 0.32 s, `TestPRReviewGateFailureMail` 0.24 to 0.26 s,
  `TestNoticeSeams_StampTheNoticesTheyPost` 0.22 to 0.23 s, `TestWiring_SerialSeamsOverAPairHub` 0.17 to 0.19 s
  and `TestSeedAndCommitBootstrap_PinsStencilsOnTheFirstSeedOnly` 0.01 to 0.02 s.
  Their sums are 2.84, 2.82 and 2.76 s.
- **Git processes.** A traced tier1 call, with `GIT_TRACE2_EVENT` set to a directory, started 16,334 git processes.
  The count at `3e7486a84`, the base this change starts from, is 15,587.
  6,133 of the 16,334 build hub templates outside any test.
  The base's template-build count was not measured, so the cause of the rise is not shown by these figures.
  The likely cause, unmeasured: the pairs the old tests added at run time moved into template builds,
  and some registrations hold the union of the pairs their steps need, while a hub copy itself starts few git processes.
  The fold shortens and merges tests; it does not cut the package's git work.

## Design decisions

- Steps over one hub copy run as ordered, non-parallel subtests.
  A parallel subtest of a parallel test waits for a free slot behind the package's other parallel tests,
  which stretches the parent test's time, so the lint test's rows run in order too.
- The reads family's chain and project steps reuse the existing beam hub registration.
  Its beam pair is added without the beam flag.
  The decision chain follows the pairs' origin records and the hub's shortname, so the beam flag does not bear on it.
- The await family stays three tests over one registration rather than one, to stay within 6 s each.
  None of the three read above 4.4 s in the tier1 calls.

## To check by hand

- `pusherfamily_integration_test.go`, `PushNowWakesAndExitsAtAHeldLock`: the step before it on the same copy,
  `RescueKeepsOneBranchUntilTheTipIsRewritten`, already writes the pair's ledger entry with `Worktree` and `Slug` through `rescueRunTips`.
  The push-now step's `found`, `Worktree` and `Slug` checks so pass whatever the verb writes; only `PushNow` still tests the verb.
  At the base the test ran over a hub of its own, where all four checks tested the verb.
- `recordsfamily_pairhub_test.go`, `recordsCarryOverStep`: the goto snapshot step before it leaves an undecodable plan-ahead record behind,
  so the check that only the support log is left dirty is looser than at the base.
- `parkedrun_integration_test.go`, `GotoToItsOwnRowThenAPendingDependencyParksItAgain`: the step before it leaves the status at Dependency-Await,
  so the step may not start from the Ahead-Await row its name says, unless `parkAtAheadAwait` rewrites the status.
- The doc comment of `TestWiring_SeamsReadConfigAndRecordsOverAPairHub` says the circling refusals run first,
  but `PairSlugOfAnswersEachWorktree` runs before them;
  its claim that no step is parallel because the steps share the repository does not hold for the steps that take their own copy.

## Merge danger

**Door:** two-way
**Blast radius:** tests
