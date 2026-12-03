# loomcli: landing tests copy prebuilt hubs and share batch calls

`internal/loomcli` is among the slowest packages exempted from the test time budget.
Its landing, queue and parent-push subtests built a hub and then added a pair per run,
and several batch scenarios each ran a landing of their own.
This change cuts the package's tier 1 time by about two fifths.
The scenarios the old tests covered are still checked, except as listed under Behaviours no longer reached.

## What changes

- **Runs hub templates.** `runshub_helper_test.go` adds `newRunsFixture`, which copies a `hubforge` registered template.
  The template holds the prime branch pushed to origin and one pair per run slug, with or without each run's work commit.
  It is built once per test binary for each start state, and the start states are listed in `runsHubStartStates`.
  A copy then writes the runs' board entries and pushes the board once.
  Finalize-queue, local-landing and parent-push tests use it in place of adding each pair to a fresh fixture.
  Some tests still add pairs live.
- **One batch for the leave-out causes.** `TestFinalizeQueue_LeavesOutAMember` gave each reason to leave a member out its own hub and landing.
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

  The test asserts that each of those members is left out with no outcome and that the leader and `three` land.
  The member with a pull-request record then lands alone through its pull request.
  The cases of a leader landing through a pull request and of a parent dirtied during the gate stay as their own subtests.
- **Merged batch flows.** The three-run batch subtest also asserts that each of its runs records, lands and keeps in its index row its own chain commit.
  It asserts too that the middle member's size is measured from the leader's commit.
  It replaces `EachRunRecordsItsOwnLandingCommit` and `ABatchOfTwoRunsNamesEachRunsOwnChainCommit`.
  The conflicting member and the member whose work the chain already holds share one batch.
  The plain landing's index row and kept tip are asserted in `TestFinalizeQueue_LandsOneRunAlone`.
- **One beam hub test.** The tests of member pairs, decision receivers, decision parent and the project record commit become `TestBeamHub_DecisionSeamsAndTheProjectRecordCommit`.
  It runs them in order over one copy of the beam hub, and removes the shortname last for the refusal.
- **A pure rule for leaving a batch member out.** In `internal/landingshed`, `memberMayLand` decides from the facts read about a run whether a batch may land it.
  A tier 0 table test has a row for each cause it decides.
  `judgeMember` reads those facts from the run's seams in the same order as before, and still stops at the first cause or failed read.
  This is the only production change, and it is meant to change no behaviour.

## Measurements

Each run was `lym gate test --host local --tier 1 --no-carry ./internal/loomcli -- -count=1` on one 12-thread machine.
The before side ran on `17b00ba3a`, and the after side on `bc05678a4`.
A figure is the package's `ok` line.

| Side | Runs | Median |
|---|---|---|
| Before (`17b00ba3a`) | 101.3, 82.8, 73.5 s | 82.8 s |
| After (`bc05678a4`) | 65.1, 39.1, 48.7 s | 48.7 s |

- Every run passed.
- Top-level test functions in the package, `TestMain` included: 415 before and 412 after.
  Tier 1 alone: 102 before and 99 after.

The package's default budget is 60 s.
One after run took 65.1 s, so the package keeps a `package_budget_exempt` row.
That row is in the hub's `gate.yaml`, outside this diff, and reads 100 s in place of 235 s.

## Behaviours no longer reached

- No test runs a batch in which only one member is left out, to show that its cause alone does not stop the others landing.
  The shared batch still asserts each of its members left out and the rest landed.

## Design decisions

- The fixtures are copied from templates, which saves adding the pairs in each test without changing what a scenario asserts.
- Where scenarios were merged, one landing call judges them all.
- `judgeMember` stops at the first cause rather than gathering every fact first.
  A run already left out gets no further fetch or board pull, and no later failed read logs it as one that could not be judged.
- The template's board entries are written in each copy, not in the template.
  A template build may not reach the board's replay, which is registered process-wide.
- The parent-push tests change only their fixture lines.

## To check by hand

- In `internal/landingshed/finalize_batch.go`, the batch's take and bisect rules (`takeBatch`, `batchMember.stands`, `bisectBatch`) still mix reads with decisions.
  They are not moved into a pure core and have no tier 0 table tests, although the aim was to move rules whose corners need tests into one.
  Only the member-judging rule is split out.
  Check that leaving the rest for a later change is acceptable.
- The after timings were not repeated on the final head.
  Commits after `bc05678a4` add the tip member's landing call and its assertions to the three-run batch subtest.
  They also restructure how the templates are registered, and make the `memberMayLand` split with its table test.
  The top-level test counts above also hold on the final head.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
