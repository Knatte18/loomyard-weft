# Raddle splits a Sketch into too many tasks

`raddle-fewer-larger-parts` · Note · enhancement, stencil, loom

## Seen (2026-12-01)

Raddle split the Sketch `board-entry-claude-account` into seven darn tasks under one project.
Most of them change the same packages, so they could only run one after another, and each paid a run's fixed cost.
The operator merged them into four by hand before release, and ruled that raddle files far too many tasks to run unattended (operator, 2026-12-01).
Raddle also filed straight away, with no wait for the operator's approval of the split.

## Idea

Tune the raddle stencil to fewer and larger parts, as the board policy asks for tasks:
merge parts that change the same packages, or that must run in series anyway, into one part;
split only where parts can run in parallel on different packages, or where one part would exceed what one run builds.
Weigh each part's fixed run cost against its size in the proposal, and state why each split stands.
