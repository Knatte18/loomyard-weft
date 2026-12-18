# loomcli tests on shared hub templates, wiring rules into loomcore

The `internal/loomcli` integration tests spent most of their git processes building hub templates and proving, through the verbs, decisions that pure packages already test.
This change makes four cuts:
- the tests share one hub template per hub shape;
- the landing queue, parent push and local landing flows keep only what needs real merges and a real origin;
- the reads and wiring families keep one step per seam kind;
- the rules the wiring seams decide between their reads move into `internal/loomcore` with table rows.

## Shared hub templates and fixture cleanup

- Every hub copy in the package's tests goes through one helper, `copyHubTemplate` in `smoke_helpers_test.go`.
  It copies a registered template and registers `waitForFixtureProcessesToExit` on the copy's test.
  A `lym loom pusher` or `lym board sync` that a verb leaves under the copy now ends before the test does.
  Running the await family alone used to fail on such a pusher.
- `waitForFixtureProcessesToExit` waits between its polls on a ticker, not in `time.Sleep`, so the test binary's sleep sampler counts no sleep for it.
- The package registers one template per hub shape:
  - the pair hub, which is the template pair alone;
  - a pushed pair hub;
  - the backend-anchor pair hub;
  - the beam hub, which is one beam pair over a seeded beam config;
  - the runs hub;
  - one queue hub, which holds every queue flow's runs and replaces four queue templates;
  - the providerless driver hubs.
  The family-named templates are gone.
- A family that reads more pairs adds them to its own copy.
  So a family run alone builds no pair it never reads.

## Landing queue, parent push and local landing

- The queue family keeps one flow per wiring shape: a run that lands alone, a batch, a failed batch that bisects, and an index row over real parents.
  The other subtests go.
  Their rules are `internal/landingshed` rows in the new `finalize_queue_rules_test.go`: the join-queue entry, the land-prefix move under the parent lock, and a failed chain restore.
- Parent push keeps two flows:
  - the held landings that settle with their done writes over a real origin;
  - a beam member's landing pushed through the beam's own target.
  `TestParentPush_DroppedAndUnrecordedLandingsOnThePrime` and `TestParentPush_LandedRunsOwnedElsewhereAreHandedOver` go.
  Their cases are `internal/runpusher` rows in the new `parent_cases_test.go`: `TestSettleParent_LandingCases`, `TestHasParentWork` and `TestClearRecordedGap`.
- `TestLocalLanding_FlowOverOneHub` keeps its real-merge and real-origin steps.
  The GitHub landing's wait on an owed parent push becomes a row in the new `internal/landingshed/locallanding_rules_test.go`.
- No production symbol is added to `internal/landingshed` or `internal/runpusher`.

## Wiring rules into loomcore

New `internal/loomcore` files hold the rules that `wiring.go`, `landingdeps.go`, `aheadwiring.go` and `pawlwiring.go` decided between their reads.
Each file has table rows:

| File | Rules |
|---|---|
| `commitpathspecs.go` | which records a status, plan or amendment commit stages |
| `runnotices.go` | run commit subjects and parent notices |
| `landrecheck.go` | the words of a failed landing re-check and the dobby that asks a beam's landing |
| `landingreads.go` | ref names, upstream classification, row entry index, record-commit flow |
| `aheadreads.go` | the Ahead-Check's dependency and plan reads |
| `wiringseams.go` | status-read classification and the Sketch finish |

The wiring keeps every read and calls the rule with the facts it read.
Refusal and notice texts keep their words.
`aheadCheckGotoGuard` and `codeBranchHoldsOwnCommit` stay as they are.
No `internal/gitrepo` read changes client, and no read moves in process.

`wiring.go` goes from 1,651 to 1,611 lines and `landingdeps.go` from 1,177 to 1,166.
Their file-length ratchet entries in `cmd/lym/filelength_test.go` drop to those lengths.

The reads and wiring family tests keep one step per seam kind that reads a real path.
Each step enters through a deps constructor or a `loomCLI` wiring member.
A step whose rule a `loomcore`, `landingshed` or `runpusher` row decides goes.
`TestWiring_RunAutonomyLeavesTheRunsKeysToTheirLayersOverABeamHub` is renamed `...OverABeamAndItsTask` and runs over the pair hub.

## Figures

Git calls come from the test binary's `lym test cost:` line, with each pattern run alone against this package's integration tests on one host.
Before figures for the whole package and the queue are from this branch's base.
The other before figures were measured on 2026-12-17, at an older base.
Every after figure is from this branch's head.

| Run | Before | After | Bar |
|---|---|---|---|
| whole package | 15,788 | 8,735 | not above before |
| queue `TestFinalizeQueue_\|TestFinalize_IndexRow` | 5,296 | 2,461 | 2,600 |
| parent push `TestParentPush_` | 3,636 | 1,311 | 1,600 |
| local landing `TestLocalLanding_` | 1,768 | 1,084 | 1,200 |
| reads `TestReadsFamily_` | 2,228 | 774 | 1,100 |
| wiring `TestWiring_` | 1,558 | 554 | 900 |
| await `TestAwait_` | 1,595 | 1,368 | |
| other tests | 1,137 | 923 | |
| records | 1,089 | 863 | |
| history `TestHistoryFamily_` | 841 | 433 | |
| pusher | 723 | 359 | |
| lint `TestLintVerbs_` | 208 | 192 | |

Each of the eleven family patterns ran alone three times on the head and exited 0 every time with no process left running.
Each run gave the same figure, bar the other tests at 925, 923 and 923.
The whole package's wall time went from 25.5s to 21.2s, and it counted no sleep seconds.
No package cost baseline is raised.

## Design decisions

- The queue keeps two steps beyond its four flows' lead steps, each over the same hub copy as its flow:
  - `ACulpritLeaderLandsNothingAndGoesToItsFixer` in the bisect flow, since no table row drives the culprit's hand-off to its fixer;
  - `AFailedEntryRemovalKeepsDone` in the lone-run flow, since no table row can make the queue's entry removal fail.
- The parent push flow of held landings keeps three steps beside its lead step.
  They are the pruned-entry, failed done-write and re-recorded done-run steps, and each needs the real board and origin.
- The beam hub's shared start is one beam pair with no member.
  The history drain's first check needs a beam with no forked pair, so a test that reads a member adds it to its copy.
- `builderbudget_test.go` and `export_test.go` are unchanged: the builder cap still holds.

## Merge danger

**Door:** two-way
**Blast radius:** loom
