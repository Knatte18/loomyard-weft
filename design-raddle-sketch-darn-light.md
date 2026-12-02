# Raddle gives a darn part from a Sketch light, and solid only when it risks data

`raddle-sketch-darn-light` · Note · enhancement, stencil, loom, profiles

## Operator decision (2026-12-02)

A darn part raddle files from a Sketch takes profile `light`, one Code-Review round, and `solid` only when it risks data.
Its size, the packages it touches or the lines it changes are no reason for `solid`: the Sketch's Discussion already reviewed its design.
A darn task made from a plain note keeps its two rounds, since nobody reviewed its design.

## Seen (2026-12-02)

The raddle stencil (`contracts/stencils/raddle/raddle-template-agent.md`) gives a darn part `light`,
and `solid` when it "risks data, changes widely or bundles unrelated changes".
Raddle used "changes widely" to give both parts of `test-package-time-budget` `solid`, one for nine packages and one for about 1,400 lines;
the orch set both back to `light` by hand.
Tokencount since 2026-11-25 puts Code-Review at 41% of all run cost, most of it in darn, where the review checks design as well as code.

## Idea

- The stencil's rule reads: a darn part takes `light`, and `solid` only when it risks data; say so in the text around the table.
- A part that bundles unrelated changes is split instead of raised to `solid`.
