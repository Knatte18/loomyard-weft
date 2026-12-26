# Let the tackler judge a stop whose log paths are missing

The tackler's prompt now reads `none` for each log path that is missing:
the stop step's trace copy, its captured stderr, the trace directory and the driver's own log.
Before, one empty path made the stencil refuse the whole prompt.
The tackler then never started, and a stop it could have settled went straight to the run's parent.
This happened to a batten run whose process resolved no trace directory.

Design decisions:

- The fallback sits in `RenderTacklerPrompt`, so it holds for every recipe, not only batten.
  The stop report's path already had it, and the prompt already tells the tackler that a path reading `none` is absent.
- The trace copy and the stderr capture get the same fallback, since the step loop can leave either one empty.
- Every other marker is still required, so a missing run id, worktree or verdict path still fails the render.
- Why no trace directory resolved in that batten process is not known, and this change does not address it.

A new row in `TestTacklerCall_SpawnPath` settles a stop with all four log paths empty.

## Merge danger

**Door:** two-way
**Blast radius:** tackler
