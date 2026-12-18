# Shared hub templates in battencli, beamcli, boardengine, fabriccli

The tests of `internal/battencli`, `internal/beamcli`, `internal/boardengine` and `internal/fabriccli`
now copy registered hub templates where several of them start from the same hub.
Each template is built once per test binary, and a copy costs far fewer git processes than building a pair.
It completes the template move the git-call study recommended for its seven packages.

## What changes

- `internal/battencli`:
  - The lifecycle steps that each added a pair to a shared hub now each copy `taskHub` and use its slug `task1`,
    mostly through the new `onOwnTaskHub`.
    The records step and the start guard's park test copy it too.
    Only the step groups that still share a hub build one.
  - `newCommandRowFixture` no longer adds a pair or resets the board's commands on cleanup.
  - The beam fork test and the start guard's refusal test share the new `beamOnlyHub`, which holds the unpushed beam `b`.
- `internal/beamcli` declares its registrations in the new `hubtemplates_integration_test.go`:
  - `beamHub` holds the unpushed beam `b`.
  - `beamRunHub` holds `b`, the unpushed pair `r` and the review pair `v`,
    forked from the code origin's branch `reviewed`.
  - `taskHub` holds the pushed pair `task1`.

  `export_test.go` gives the external tests `BeamHub` and `TaskHub`.
- `internal/boardengine` declares its registrations in the new `hubtemplates_integration_test.go`:
  - `reconcileTaskHub` holds the prime's records branch on origin and the published pair `task`.
  - `reconcileTaskFinishedHub` holds the same with the pairs `task` and `finished`.
  - `pushedPairHub` holds a pair whose branches a priming push put on origin.

  The board-replay pair scenarios that shared a hub now take a copy each, and `addPushedPair` is replaced by `pushedPairOf`.
- `internal/fabriccli` declares `beamHub`, which holds the unpushed beam `beam`.
  The anchor test's view-action step and `TestCommand_PullHub` copy it.
- Every test that writes to a template's hub takes its own copy.
  No registration holds a second clone:
  `anchor_integration_test.go`, `hubpull_integration_test.go` and `boltreplay_integration_test.go`
  still call `hubforge.CloneSecond` in the test.
- `docs/research/test-git-call-sources.md` and its index entry keep `status: open`.
  They record that the template recommendation was acted on in all seven packages,
  by `hubforge-onerepo-fabric-teardown` and `hubforge-batten-beam-board-fab`, with second clones still built per test.
  The `internal/battencli` and `internal/fabriccli` restructure stays open for `batten-fabric-test-restructure`.

## Measured git processes

The four packages' tests up to the integration level ran together on host `neve`, with no result reused from an earlier run.
The before run was on the base `e9d3b7622` and the after run on that base plus the template changes.
Commits that came later format the changed files, move some template copies ahead of the replay install
and correct two file header comments; the figures were not measured again after them.

| package | git before | git after | fall | target | processes before → after | sleep s before → after |
|---|---|---|---|---|---|---|
| `internal/battencli` | 10,667 | 9,345 | 1,322 | 1,200 | 10,667 → 9,345 | 0 → 0 |
| `internal/beamcli` | 3,864 | 3,246 | 618 | 1,150 | 3,866 → 3,247 | 3 → 2 |
| `internal/boardengine` | 5,773 | 5,197 | 576 | 1,100 | 5,773 → 5,197 | 0 → 0 |
| `internal/fabriccli` | 4,980 | 5,041 | −61 | none | 4,987 → 5,048 | 7 → 7 |

- Before: measured `2026-12-18T15:45:12+01:00`, host `neve`.
- After: measured `2026-12-18T15:58:01+01:00`, host `neve`.
- `internal/battencli` meets its target.
- `internal/beamcli` and `internal/boardengine` fall short of their targets.
  Each fall alone passes half its target (575 and 550),
  and the fall plus the git the remaining per-test hubs still build reaches it:
  618 + 1,171 for beamcli, 576 + 1,126 for boardengine.
  Those counts come from one census run of each of the two packages, one test at a time.
  They cover fixture git processes started by the production git layer, not a test's own direct git calls.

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

`internal/fabriccli` has no target here; its target moves to `batten-fabric-test-restructure`.
Its remaining pair builds sit in scenarios that each start from a hub no other test shares:
`TestCommand_RemoveScenario` (pairs added mid-scenario), the anchor test's pair-move steps,
and the add-and-reconcile, clean-hub, merge-scenario and required-seams tests.
Sharing them takes a reorder or split of those scenarios.
No census run counted their git processes.

## Design decisions

- Templates use the existing `hubforge.Registration` and `CopyRegistered`, and `hubforge` is unchanged.
  A pair with plain options is listed in the base shape, and a pair with options is added in the build function.
- A registration exists only where at least two tests or table rows copy it, and it lives in its package's test files.
- A test whose slug was only a name takes the template's slug; slugs that carry meaning stay.
- A test that needs one pair more than a template holds copies it and adds that pair itself.
- `TestRunDobbyWith_TracesEachExitBeforeRun` now adds the beam `b` after `task1`, the reverse of before,
  so it starts from `taskHub`.
- In fabriccli's anchor view-action step, the beam pair now exists before the step's `sub/.keep` commit,
  so the beam's worktree lacks that file.
  The step waits on a view action owned by the beam's slug and does not read the file.

## To check by hand

- `internal/fabriccli`'s git count rose by 61 although its new template has two users; the cause was not examined.
- Read the test diffs for any dropped assertion, especially in tests whose slug changed:
  - battencli's lifecycle steps and start guard tests;
  - boardengine's absent-pair reconcile rows, which now use `task` and `finished`;
  - the board-replay pair scenarios, which now use `pushedpair`;
  - the rejected prime records push row, which now uses `task`;
  - `TestArbiterHoldsChildStop`, which now uses `task1`;
  - fabriccli's anchor view-action step (`helm` to `beam`) and `TestCommand_PullHub` (`b` to `beam`).

## Merge danger

**Door:** two-way
**Blast radius:** tests
