# loomcli: landing tests copy prebuilt hubs and share batch calls

`internal/loomcli`'s tier 1 tests spent most of their time building fixtures.
Every landing, queue and parent-push subtest built a hub, then added and pushed a pair per run, and the batch subtests then ran one landing call per case.
This change cuts the package's tier 1 time by about two fifths, with every scenario the old tests covered still checked.

## What changes

- **Runs hub templates.** `runshub_helper_test.go` adds `newRunsFixture`, which copies a `hubforge` registered template.
  The template holds the prime branch pushed to origin and one pair per run slug, with or without each run's work commit.
  It is built once per test binary for each slug list.
  A copy then writes the runs' board entries and pushes the board once.
  The finalize-queue, local-landing and parent-push tests take it in place of `newParentFixture` plus one `addRun` per run.
  Tests that add beam pairs still add those pairs live.
- **One batch for every leave-out cause.** `TestFinalizeQueue_LeavesOutAMember` had one hub and one landing per reason a batch leaves a member out: 13 subtests.
  Now one batch holds a member per cause and is landed by one call:
  - ended on origin;
  - its parent owned by another machine;
  - a fixer change;
  - GitHub's rules;
  - a failed judging read;
  - paused, moved or orphaned after the batch was taken;
  - seams that cannot be built;
  - behind origin;
  - a pull-request record;
  - owned elsewhere;
  - a land blocker.

  The test asserts each member left out with no outcome, the leader and `three` landed, and the pull-request member then landing alone through its pull request.
  The leader-through-a-pull-request and dirtied-parent cases stay as their own subtests, since they stop the whole batch.
- **Merged batch flows.** The three-run batch subtest also asserts that the leader and a member each record, land and keep in their index row their own chain commit.
  It also asserts the member's size is measured from the leader's commit.
  So `EachRunRecordsItsOwnLandingCommit` and `ABatchOfTwoRunsNamesEachRunsOwnChainCommit` go.
  The conflicting member and the member whose work the chain holds share one batch.
  The plain landing's index row and kept tip are asserted in `TestFinalizeQueue_LandsOneRunAlone`.
- **One beam hub test.** The four tests over the beam hub (member pairs, decision receivers, decision parent, project record commit) become `TestBeamHub_DecisionSeamsAndTheProjectRecordCommit`.
  It runs them in order over one copy, and removes the shortname last for the refusal.

No production code changes.

## Measurements

Each run was `lym gate test --host local --tier 1 --no-carry ./internal/loomcli -- -count=1` on one 12-thread machine.
The before and after runs alternated, so both sides saw the same load.
The before side ran on a detached checkout of `17b00ba3a`, and the after side on `bc05678a4`.
A figure is the package's `ok` line.

| Side | Runs | Median |
|---|---|---|
| Before (`17b00ba3a`) | 101.3, 82.8, 73.5 s | 82.8 s |
| After (`bc05678a4`) | 65.1, 39.1, 48.7 s | 48.7 s |

- The one-minute load ran between 20 and 48 during the runs, so single runs vary widely; one after run reached 65.1 s.
- Every run passed.
- Top-level test functions in the package, `TestMain` included: 415 before and 412 after; tier 1 alone: 102 before and 99 after.
- The tier 1 tests' summed durations, each top-level test counted once, were 1,042, 711 and 776 s before (median 776 s).
  After, they were 636, 420 and 473 s (median 473 s).

The package's default budget is 60 s.
Because an after run reached 65 s, the package keeps a `package_budget_exempt` row, lowered from 235 s to 100 s in hub config outside this change.

## Behaviours no longer reached

- The index row of the last member of a batch, the one whose commit is the chain's tip, is no longer asserted.
  The rows of the leader and of a middle member are, so only a fault specific to the chain's last member would pass.
- Each leave-out cause is no longer shown to leave a member out in a batch where it is the only cause.
  Each member is still asserted left out, and the rest of the batch still landed.

## Design decisions

- The fixtures are copied from templates rather than built by more broadly merged tests.
  Most of the time went to adding pairs, and the template removes that cost without changing what any scenario asserts.
- Scenarios were merged only where one landing call judges them all: the leave-out causes, the conflicting and held members, and the three-run batch.
  Scenarios that end the call (a stuck batch gate, a released lock, a changed owner, a bisection) still run one call each.
- The batch's take, judge and bisect rules live in `internal/landingshed`, which has no tier 0 table tests of them.
  Moving them into a pure core is a refactor of that package, left for a change of its own; until then the loomcli flows are what test them.
- The template's board entries are written in each copy, not in the template.
  A template build may not reach the board's replay, which is registered process-wide.
- The parent-push tests keep their bodies.
  Only their fixture lines change, so a concurrent edit to the same file merges.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
