# Fold heddleengine's hub tests into flows that build each hub once

`internal/heddleengine` is among the costlier Go test packages by the processes and git calls its tests start.
Its unit tests render over plain temporary directories and start none;
the cost comes from the hubs its integration tests clone.
This change cuts the full hub clones those tests run from five to three and keeps every rule they checked.

- `render_integration_test.go` is deleted.
  Its two rows render by hand and expect every file target at a prime's anchor, with no warning and no untracked file.
  Both move onto hubs that other flows already build, sharing the helper `requireRenderAtPrime`:
  the unanchored row closes `TestSeam_PullTakeIn`, and the anchored row opens `TestAnchoredHub_RenderAndClone`.
- `TestAnchoredHub_RenderAndClone` replaces `TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam`.
  It copies the `backend` hub template instead of building a hub with `NewHub`, renders into it,
  then clones its remotes with the seam installed.
  The cloned prime does not take the copy's `backend` anchor,
  so the test builds the rendered file's path from the anchor the clone's output reports.
- `TestSeam_PullTakeIn` stands in for the other machine with a plain git clone of the code remote
  instead of `hubforge.CloneSecond`, and pushes the changed heddle store to the hub's own records remote.
- `TestBoltReplayOfHeddleEntries` runs its two steps in order on one hub instead of a hub each.
  The first step pushes the board when it ends, so the second starts from a store both sides share.
  A failed first step ends the flow.

No production code changes.

## Figures

| | before | after |
|---|---|---|
| processes | 428 | 329 |
| git calls | 428 | 329 |
| top-level tests | 25 | 24 |

Before is the package's recorded integration-test baseline on the farm.
After is one integration-test run of the package on the farm, on the branch tip.

## To check

- The after column in `## Figures` must come from the branch tip, not an earlier tree.
  The farm run on `ebf3d64cb` reported 329 processes and 329 git calls.

## Merge danger

**Door:** two-way
**Blast radius:** tests
