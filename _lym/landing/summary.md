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
    It no longer adds the pair through the `add` verb, and no longer removes it again for the steps after it.
- `internal/battencli` declares `oneRepositoryHub`, the one-repository hub with no pair.
  The catch-up test of a records store that lost its fetch refspecs and the catch-up read of a run with no pair copy it in place of building one each.
- `docs/research/test-git-call-sources.md` and its index entry stay `status: open` and record this restructure.
  `internal/battencli`'s code-under-test share stays open.

## Measured git processes

Both packages' tests ran together up to the integration level, with no result reused from an earlier run.
The before run was on the base `f23830443` and the after run on this change's final tree.

| package | git before | git after | fall | processes before → after | sleep s before → after |
|---|---|---|---|---|---|
| `internal/fabriccli` | 5,041 | 4,720 | 321 | 5,048 → 4,727 | 7 → 8 |
| `internal/battencli` | 9,345 | 9,300 | 45 | 9,345 → 9,300 | 0 → 0 |

- Before: measured `2026-12-18T17:15:20+01:00`, host `septim`.
- After: measured `2026-12-18T17:27:20+01:00`, host `septim`.

`internal/fabriccli`'s target was a fall of 500 git processes, at least half of it measured.
Its measured fall of 321 passes that half.
The tests that still build a hub of their own make up the rest,
counted in one census of the final tree, one test at a time, on host `neve`.
Each count is the fixture git processes the production git layer starts in that test, by an absolute path or with `-c core.hooksPath=…`.

| test | git | why it stays |
|---|---|---|
| `TestCommand_PullHub` | 90 | second clone |
| `TestCommand_HubWithoutItsBoltNamesTheResetClone`, the one-repository row | 80 | only user of a one-repository hub |
| `TestCommand_CleanHubScenario` | 60 | its pair inherits configs seeded first |
| `TestCommand_Anchor`, the child step | 60 | the child forks from the copied pair |
| `TestCommand_Anchor`, the second-clone step | 51 | second clone |
| `TestCommand_AddAndReconcileOverOneHub` | 22 | its pair is unpushed and reanchored |

The fall plus those 363 reaches 684, past the target of 500.
`internal/battencli` has no target.

## Design decisions

- A template exists only where several tests or steps copy it.
  A template one test copies costs its build plus a copy, so the anchor test's second-clone step keeps building its own hub.
- A copy costs about 21 git processes, a pair about 65 and a registered template's build about 127.
  A pair build moves into a template only where at least three copies replace pair builds.
- A step that only needs a pair copies its own hub, so it no longer runs verbs to restore a hub other steps share.
- The one-repository template is copied before `BOARD_SKIP_GIT` is set, so the template build never runs under it.

## To check by hand

- Read the anchor pair-move steps: their pair tracks `sub/` on its own warp with an unpushed commit, where before the prime tracked it and pushed.
- Read the push-and-unwire step: it reads the pair's warp branch from its checkout, not from the slug.

## Merge danger

**Door:** two-way
**Blast radius:** tests
