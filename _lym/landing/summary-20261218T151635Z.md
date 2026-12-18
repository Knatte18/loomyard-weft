# Shared hub templates in battencli, beamcli, boardengine, fabriccli

The tests of `internal/battencli`, `internal/beamcli`, `internal/boardengine` and `internal/fabriccli` start from registered hub templates.
Before, each of them built its own hub and pairs.
Each template is built once per test binary, and every test that uses one copies it.
The aim is fewer git processes per test run: a pair built through fabric's real verbs costs tens of git processes, a copy about seven.
This change moves `internal/battencli` and `internal/beamcli`, which share the beam-pair shapes, and then `internal/boardengine` and `internal/fabriccli`.
It completes the template move the git-call study recommended for its seven packages.

## What changes

- `internal/battencli`:
  - The lifecycle steps that each added a pair of their own now each copy `taskHub` and use its slug `task1`, through the new `onOwnTaskHub`.
    The same goes for the records step and the start guard's park test.
    A step group with no shared steps no longer copies a group hub.
  - `newCommandRowFixture` no longer adds a pair.
  - The beam fork test and the start guard's refusal test share the new `beamOnlyHub`, which holds the unpushed beam `b`.
- `internal/beamcli` declares three registrations in the new `hubtemplates_integration_test.go`:
  - `beamHub` holds the unpushed beam `b`.
  - `beamRunHub` adds the unpushed pair `r` and the review pair `v`, forked from the code origin's branch `reviewed`.
  - `taskHub` holds the pushed pair `task1`.

  `export_test.go` gives the external tests `BeamHub` and `TaskHub`.
- `internal/boardengine` declares three registrations in the new `hubtemplates_integration_test.go`:
  - `reconcileTaskHub` holds the prime's records branch on origin and the published pair `task`.
  - `reconcileTaskFinishedHub` holds the same with the pairs `task` and `finished`.
  - `pushedPairHub` holds a pair whose branches a priming push put on origin.

  The board-replay pair scenarios, which shared one hub each, now take a copy each, and `addPushedPair` is gone.
- `internal/fabriccli` declares `beamHub`, which holds the unpushed beam `beam`.
  The anchor test's view-action step and `TestCommand_PullHub` copy it.
- Every test that writes takes its own copy.
  No registration holds a second clone:
  `anchor_integration_test.go`, `hubpull_integration_test.go` and `boltreplay_integration_test.go` still call `hubforge.CloneSecond` in the test.
- `docs/research/test-git-call-sources.md` and its index entry keep `status: open`.
  They record that the template recommendation was acted on in all seven packages,
  by `hubforge-onerepo-fabric-teardown` and `hubforge-batten-beam-board-fab`, with second clones still built per test.
  They leave the `internal/battencli` and `internal/fabriccli` restructure to `batten-fabric-test-restructure`, and keep the item `git-lookups-in-process` wrote.

## Measured git processes

Each package's whole test suite ran on this machine, host `neve`, with the packages' heaviest test set and no carried results.
The before run was on the base `e9d3b7622`, the after run on this change's final commit.
Figures are each package's latest cost entry, read right after its run.

| package | git before | git after | fall | target | processes before → after | sleep s before → after |
|---|---|---|---|---|---|---|
| `internal/battencli` | 10,667 | 9,345 | 1,322 | 1,200 | 10,667 → 9,345 | 0 → 0 |
| `internal/beamcli` | 3,864 | 3,246 | 618 | 1,150 | 3,866 → 3,247 | 3 → 2 |
| `internal/boardengine` | 5,773 | 5,197 | 576 | 1,100 | 5,773 → 5,197 | 0 → 0 |
| `internal/fabriccli` | 4,980 | 5,041 | −61 | none | 4,987 → 5,048 | 7 → 7 |

- Before: measured `2026-12-18T15:45:12+01:00`, host `neve`.
- After: measured `2026-12-18T15:58:01+01:00`, host `neve`, all 3,406 tests passed.
  Two earlier after runs on intermediate trees also passed.
  The first, measured `15:53:33+01:00`, had beamcli at 3,315 and boardengine at 5,262 before the last three template moves.
- `internal/battencli` meets its target.
- `internal/beamcli` and `internal/boardengine` fall short of their targets.
  Each fall alone passes half its target (575 and 550).
  The fall plus the git the remaining per-test hubs still build reaches the target: 618 + 1,171 for beamcli, 576 + 1,126 for boardengine.
  Those counts come from one census run of each package on the final tree, one test at a time.
  A census counts the fixture git processes whose root process is the production git layer, so it leaves out a test's own direct git calls.

Tests whose hub stays built per test, with the git each still builds:

| package | test | git | why it stays |
|---|---|---|---|
| beamcli | `TestDobbyRuns_ReadsTheLandOutcomeTheLandingCommitTheEndedEntryThePairAndTheMotifRecipe` | 408 | only user of its pairs |
| beamcli | `TestDobbyRuns_ReadsWhetherAPausedRunsWorkReachedItsParent` | 234 | only user |
| beamcli | `TestTearDownLeftovers_RemovesALandedACancelledAndAHaltedReviewPairAndTheirWorkspaceFolders` | 147 | only user |
| beamcli | `TestDobbyRuns_PairAtItsOwnAnchor` | 118 | slugs carry meaning |
| beamcli | `TestStart_RefusesBeforeTheReconcile` | 81 | two pairs beyond `beamHub` |
| beamcli | `TestHubIntakeDeps_ReadsTheBoard` | 60 | pair added after the row's board writes |
| beamcli | `TestHubLandDeps_PushBeamRefusesWhileTheBeamHoldsLandings` | 60 | only user of a pushed beam |
| beamcli | `TestLand_RunsFromATaskPair` | 21 | one pair beyond `beamHub` |
| beamcli | `TestHubStopWorktrees_SplitsBeamsFromTaskPairs` | 21 | one pair beyond `beamHub` |
| beamcli | `TestRunDobbyWith_TracesEachExitBeforeRun` | 21 | one pair beyond `taskHub` |
| boardengine | `TestReconcileOrigin_EndedRuns`, the row on each pair's own run record | 408 | only user; slugs carry meaning |
| boardengine | `TestReconcileOrigin_EndedRuns`, the row tearing down pairs origin's board marks done | 350 | only user; slugs carry meaning |
| boardengine | `TestBoltReplayByEntry`, the rejected board push onto a one-repository origin | 132 | second clone |
| boardengine | `TestReconcileOrigin_OwnedElsewhere`, the task member of a beam | 118 | only user |
| boardengine | `TestReconcileOrigin_EndedRuns`, the run scope ending its own run | 118 | only user |

`internal/fabriccli` carries no target in this change.
Its pair builds sit in scenario tests that each start from a hub no other test shares, so a template would save nothing there.
Those tests are `TestCommand_RemoveScenario` (five pairs added mid-scenario),
the anchor test's pair-move group (four pairs after a code commit),
and one pair each in the add-and-reconcile, clean-hub, merge-scenario and required-seams tests.
Sharing them takes a reorder or split of those scenarios, which `batten-fabric-test-restructure` owns together with fabriccli's target.

## Design decisions

- Templates use the existing `hubforge.Registration` and `CopyRegistered`.
  A pair with plain options is listed in the base shape, and a pair with options is added in the build function through `AddPairWith`.
  `hubforge` is unchanged.
- A registration exists only where at least two tests or table rows copy it.
  It lives in its package's own test files.
- A test whose slug was only a name takes the template's slug.
  Slugs that carry meaning stay.
- A test that needs one pair more than a template holds copies it and adds that pair itself.
- `TestRunDobbyWith_TracesEachExitBeforeRun` now adds the beam `b` after `task1`, the reverse of before, so it starts from `taskHub`.
- In fabriccli's anchor view-action step, the beam pair now exists before the step's `sub/.keep` commit, so the beam's worktree lacks that file.
  The step waits on a view action owned by the beam's slug and does not read the file.

## To check by hand

- Read the four packages' test diffs for any dropped assertion, especially in tests whose slug changed:
  - battencli's lifecycle steps and the start guard tests;
  - boardengine's absent-pair reconcile rows, which now use `task` and `finished`;
  - the board-replay pair scenarios, which now use `pushedpair`;
  - the rejected prime-records push row, which now uses `task`.

## Merge danger

**Door:** two-way
**Blast radius:** tests
