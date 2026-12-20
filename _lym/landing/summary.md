# Fold heddleengine's hub tests into flows that build each hub once

`internal/heddleengine`'s unit tests render over plain temporary directories and start no process.
Every process and git call the package's tests start comes from its integration tests, through the hubs they clone.
This change cuts the full hub clones those tests run from five to three and keeps every rule they checked.

- `render_integration_test.go` is deleted.
  Its two rows, a render by hand writing every file target at a prime's anchor with no warning and no untracked file, move onto hubs other flows already build:
  the unanchored row closes `TestSeam_PullTakeIn`, and the anchored row opens `TestAnchoredHub_RenderAndClone`.
  The shared check is the helper `requireRenderAtPrime`.
- `TestAnchoredHub_RenderAndClone` replaces `TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam`.
  It copies the `backend` hub template instead of building a hub with `NewHub`, renders into it, then clones its remotes with the seam installed.
  It reads the cloned prime's path from the anchor the clone's output reports.
- `TestSeam_PullTakeIn` stands in for the other machine with a plain git clone of the code remote instead of `hubforge.CloneSecond`,
  and pushes the changed heddle store from the hub's own records remote.
- `TestBoltReplayOfHeddleEntries` runs its two steps in order on one hub instead of a hub each.
  The first step pushes the board when it ends, so the second starts from a store both sides share, and a failed first step ends the flow.

No production code changes.

## Figures

| | before | after |
|---|---|---|
| processes | 428 | 329 |
| git calls | 428 | 329 |
| top-level tests | 25 | 24 |

Before is the package's tier2 baseline on the farm.
After is one tier2 run on the farm (septim) of the tree before the last commit.
In that run, one assertion failed: the cloned prime's path in `TestAnchoredHub_RenderAndClone`, which read under the source hub's anchor.
The failure came after the clone had run, so the run started every process the flow starts.
The last commit changes only that path.
The test of the fixed tree has not run yet.

## To check

- `TestAnchoredHub_RenderAndClone`'s clone step passes with the path read from the clone's reported anchor.

## Merge danger

**Door:** two-way
**Blast radius:** tests
