# loomcli: merge hub flows onto fewer copies, pairs and templates

`internal/loomcli`'s tests that run git now share hub copies and pairs where their steps do not collide,
and drop steps whose behaviour another flow step or another package's test already asserts.
Production code does not change.

## What changes

- **Smoke flow (`TestSmokeProviderlessHubFlows`).** The copy adds five pairs in place of ten.
  The stand-in shuttle scenarios (burler attach, lead-seat harvest and rerun, gate re-prompt) run serially on one pair.
  The runs-strand start folds into the llm-seeded scenario,
  and the unreplaceable-strand resume folds into the step-verbs scenario with one `loom step` in place of three.
- **Driver tests.** `TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver` copies the driver-strand template,
  so its own template and shuttle config go.
- **One copy per merged test:**
  - the two parked-run tests become `TestAwait_ParkedRunGotoLeavesItPausedThenMergesTheParentOnceItsDependencyLands`;
  - the two broker-run tests become `TestBrokerRunCmd_RecordsEachKindsRefusalAndRelaunchesInAPairOfAnyRecipe`;
  - the resume refusal and the origin-record heal become `TestLoomResumeRefusesWithoutLiveDriverAndBootstrapHealsAnOriginRecord`,
    and `bootstrapheal_integration_test.go` is deleted.
- **Queued Finalize.** The four queue tests become `TestFinalizeQueue_RunsLandOverOneHub`, one copy and five phases:
  a batch, a lone run, a bisected batch, a pull-request landing with its index row, and a failed entry removal.
  The queue template adds ten pairs in place of twelve.
  The pull-request phase starts with a pusher pass, so the parent owes no landing an earlier phase left.
- **Parent push.** The beam member's push through the beam's target is a step of
  `TestParentPush_HeldLandingsSettleWithTheirDoneWrites`,
  which lands on the runs template's own worked pairs in place of two pairs it added.
- **Local landing.** One run lands through the transient stop and the resume, in place of two runs.
- **Await, pusher and notice seams.** The drift recapture runs on the merge flow's copy.
  The board-push seam test joins `TestPusher_SeamsOverAHubWithOnePair`,
  and the paused-pair guard joins `TestNoticeSeams_StampTheNoticesTheyPost`;
  `pusher_integration_test.go` and `prepush_skip_integration_test.go` are deleted.
- **Reads, records and lint families.**
  - The reads flow adds two pairs in place of four: the peer pair also stands as the dependency.
  - Its peers and ahead steps seed the board with one commit, where each board write used to commit and push.
  - The board note filer runs in the serial records test with the board's git skipped.
  - The parent-merge lint step runs one scenario with two merges in place of four rows.

## Figures

Git processes started by one run of the package, before and after:

| Run | Before | After |
|---|---|---|
| tier1 | 7,763 | 6,307 |
| tier2 | 9,515 | 7,433 |

- **Before** is the newest per-tier cost from `lym gate report`, measured on 2026-12-19 on the base commit.
- **After** is a git census of `3ac949ca2`, one call per tier with `-parallel 1`,
  by the method of `docs/research/git-call-census.md`.
  That tree still failed four subtests, which `cb335553a` fixes,
  so their unfinished steps are missing from the after count.
- The cut is about a fifth per tier, short of the half the change aimed for.
- In the tier1 census, the three landing flows start about 1,960 of the processes:
  queued Finalize 972, held parent landings 569 and local landing 423.
  Template builds start 1,436, and the queue template's build alone starts 559.
  Almost all of the landing flows' git is the landing code's own reads and pushes, not fixture setup:
  the queue flow's processes are 907 code and 65 fixture.
- No test in `internal/landingshed` or `internal/runpusher` covers the remaining landing steps over a real hub.
  So cutting further would drop behaviour no other test asserts.
- The tier2 run also runs the tier1 tests, so its count can fall only with tier1's.

## Design decisions

- **What a step may be dropped for.** A step is dropped only when a step of the same flow,
  or a named test of the package that owns the rule, asserts the same behaviour.
  The dropped steps and their covering tests:
  - The batch's third landing: the second member's landing asserts the same member pattern.
  - The PR-review mail row `ARefusalIsMailedToTheSessionOncePerHead`: the cleared-head row also checks that a head is mailed once.
  - The parent-merge lint rows: `internal/pattern`'s `TestHeadroom` rows and `internal/loomshed`'s gate rows hold the merge cases.
  - The test-tiers lint row that lints a committed break against a base: `internal/tierlint`'s `TestLint_ChangedTestFiles` rows hold it.
    The `lint-tiers` verb's own `--base` path is no longer driven over a commit.
  - The headroom parity row at equal size: `internal/loomshed`'s gate rows hold it for the plan gate.
    The `validate-plan` command's done verdict for that row is no longer asserted.
  - The second start over an existing status file in `TestLoomVerbsOverABadReedPair`.
    The first start of the same subtest asserts the stamp and that nothing spawned.
    `TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps` asserts one status strand per start.
- **What is kept.** Steps that looked covered elsewhere stay where no covering test pins the same behaviour.
  These are the await refusal over an uncommitted file, the pruned and re-recorded landings,
  the detached-worktree restore refusals, the beam target choice and the PR-review mailing rule.
- **Kept apart.** The PR-review mail and notice-seam tests both write the pair's beam config, so they keep a copy each.
  The four beam-hub tests also keep their own copies, since each needs its child pair forked at its own point.
- The builder call cap stays at 230; the count fits under it.

## To check by hand

- No full tier1 or tier2 run of `cb335553a` has run. The merged flows' step order is new, and so are the four fixes.
- A clean count needs a census of the final tree, or the per-tier cost `lym gate report` records for it.
- The runs-strand start now runs on the same pair after the plain llm-seeded start, which removes that start's status strand first.

## Merge danger

**Door:** two-way
**Blast radius:** tests
