# Let the tackler judge a stop whose log paths are missing

A batten run halted, and the tackler never started, because its prompt could not be filled:
the `driver_log` and `trace_dir` markers were empty, and the stencil refuses an empty marker.
The stop went to the orch, although a resume would have been enough.

`RenderTacklerPrompt` now fills a missing trace copy, stderr capture, trace directory or driver log with `none`,
as it already did for the stop report.
The header comment of `shed-template-tackler` says so.

The batten driver still passes empty paths when no trace directory resolves in its process.
Why none resolved in that run has not been looked into.

## Merge danger

**Door:** two-way
**Blast radius:** tackler
