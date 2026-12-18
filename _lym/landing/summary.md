# Share fabriccli's and battencli's test hubs to cut their git processes

The tests of `internal/fabriccli` and `internal/battencli` built pairs per test where several tests start from the same hub,
and some steps ran verbs only to put a shared hub back the way later steps expect.
This change groups those tests by the hub they need, so more of them copy a template that is built once per test binary.

## What changes

- `internal/fabriccli`:
  - The new `landedPairHub` template holds the pushed pair `landed`, a records commit origin lacks and the pair's landing commit, unpushed on the prime.
    Each step of `TestCommand_RemoveScenario` copies it in place of adding its own landed pair to one shared hub.
    The settling of a gone pair's pending record and the owed landing's refusals share one copy.
    The settling runs first and touches no pair.
  - `TestInstallRequiredSeams`, the merge scenario's target-pair step and the anchor test's three pair-move steps copy the closed one-pair shape, slug `pair`.
    The pair-move steps run in parallel, each on its own copy, and track `sub/` on the pair's warp, not the prime's.
    The child step forks its child from that pair.
  - The hub-mutation scenario's push-and-unwire step copies the one-pair shape.
    It no longer adds the pair through the `add` verb, and the other steps never see that copy.
    It still removes the pair after `unwire --apply`, as the check that an unwired pair can be removed.
  - The other steps of `TestCommand_HubMutationScenario` keep their verb runs and their one shared hub.
- `internal/battencli` declares `oneRepositoryHub`, the one-repository hub with no pair.
  The catch-up test of a records store that lost its fetch refspecs and the catch-up read of a run with no pair copy it in place of building one each.
  The dobby readings test of a parked run's slot copies the one-pair shape for its run `pair`, in place of adding that run's pair.
  The tests below keep their own builds:

  | test | why it stays |
  |---|---|
  | `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn` | five runs of distinct slugs and states; the template pair's slug fits one, and the other four are added per run |
  | `TestBeamLanding_ReachesWorktreeCreateSkip` | six beam pairs of distinct slugs and parents, one with a lost origin record; no other test copies that shape |
  | `TestReviewTask_PairStandsWhileOriginHoldsTheBranch` | its one pair is added over an origin branch, a start state no other test shares |
  | `TestNoticesReachDriversParent` | one member pair added under the beam template's beam; no other test shares it |

  The `TestBattenIntegration_Rows` subtests and `TestWorktreeCreate_ForksFromTheBeam` stay too:
  their git is mostly the code under test, such as 613 and 688 code processes in two rows,
  and cutting it is the pure-core split of the batten rows that the study recommends separately, which this change does not build.
- `docs/research/test-git-call-sources.md` and its index entry stay `status: open` and record this restructure.
  `internal/battencli`'s code-under-test share stays open.

## Measured git processes

Both packages' tests ran together up to the integration level, with no result reused from an earlier run.
The before run was on the base `f23830443` and the after run on tree `9c7c8085e`, not on the tree that lands.

| package | git before | git after, tree `9c7c8085e` | fall, tree `9c7c8085e` |
|---|---|---|---|
| `internal/fabriccli` | 5,041 | 4,720 | 321 |
| `internal/battencli` | 9,345 | 9,300 | 45 |

The tree that lands differs from tree `9c7c8085e`:
the push-and-unwire step runs `remove`, which the before run also counted,
and the dobby readings test copies the one-pair template.
Neither is in the measured figures, so `internal/fabriccli`'s fall on the tree that lands is somewhat below 321.

`internal/fabriccli`'s target was a fall of 500 git processes, at least half of it measured.
The measured fall of 321 passes that half, but no measurement shows the full 500: the target is missed as measured.
These tests of `internal/fabriccli` still build a hub of their own:

| test | why it stays |
|---|---|
| `TestCommand_PullHub` | second clone |
| `TestCommand_HubWithoutItsBoltNamesTheResetClone`, the one-repository row | only user of a one-repository hub |
| `TestCommand_CleanHubScenario` | its pair inherits configs seeded first |
| `TestCommand_Anchor`, the child step | the child forks from the copied pair |
| `TestCommand_Anchor`, the second-clone step | second clone |
| `TestCommand_AddAndReconcileOverOneHub` | its pair is unpushed and reanchored |

`internal/battencli` has no target: its restructure goes no further here, and the remaining work on its code-under-test share is left open.

## Design decisions

- A template exists only where several tests or steps copy it.
  A template one test copies costs its build plus a copy, so the anchor test's second-clone step keeps building its own hub.
- A pair build moves into a template only where at least three copies replace pair builds,
  since the template's own build is one more build and each copy costs git processes too.
- A step that only needs a pair copies its own hub, so it no longer runs verbs to restore a hub other steps share.
- The one-repository template is copied before `BOARD_SKIP_GIT` is set, so the template build never runs under it.

## To check by hand

- Read the anchor pair-move steps: their pair tracks `sub/` on its own warp with an unpushed commit, where before the prime tracked it and pushed.
- Read the push-and-unwire step: it reads the pair's warp branch from its checkout, not from the slug.
- Read the dobby readings test of a parked run's slot: its run `pair` is the copied template's pair, not one added by the test.
- Read the figures above as those of tree `9c7c8085e`: they include neither the `remove` run in the push-and-unwire step nor the dobby readings test's template copy.

## Merge danger

**Door:** two-way
**Blast radius:** tests
