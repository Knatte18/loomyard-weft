# Raddle chooses arras only when darn cannot build the part, and an arras task with a Sketch runs light

`raddle-arras-only-when-needed` · Task · enhancement, stencil, loom, board, profiles

Depends on: [`hub-view-board-cost`](design-hub-view-board-cost.md)

## Seen

`lym report cost --since 2026-12-13` priced seven landed `arras` runs with profile `solid` at a mean of $53.02 and 17.19 hours each,
about a third of the window's spend,
against $7.17 for a `darn` run with `light` and $14.07 for a `darn` run with `solid`.
The operator reads raddle as too quick to choose `arras` (operator, 2026-12-14).

Two causes in the code:

- `contracts/stencils/raddle/raddle-template-agent.md` makes `darn` the default and keeps a part `arras` when it shares one interface or data shape a single plan must fix.
  That test is loose: almost any part with more than one file shares some shape.
- The template gives a `darn` part a profile rule (`light`, `solid` only on data risk) and an `arras` part none,
  so every `arras` part takes the recipe default, `solid` (`lym board profiles` `defaults`).

## Idea

Choose `arras` only when a `darn` part cannot build the work: a part past the 2,000-line `darn` cap with no seam,
or work whose cards a single `darn` writer cannot hold in one session.
Make the part's `cost_line` name which of those holds, and have the raddle checks refuse an `arras` part whose `cost_line` names neither.
## Profile of an `arras` part (operator, 2026-12-14)

An `arras` task with a stored decision record (a Sketch) always runs with the profile `light`,
a standing rule decided long ago that no code enforces today:
the seven runs above were `arras` with a stored record, all at `solid`.
The Discussion already reviewed its design, so the extra review `solid` buys is spent twice.

- The raddle template states it, and raddle's checks refuse an `arras` part with any other profile.
- A discussed `arras` task with no profile resolves to `light`, not the recipe default.
- An `arras` task with no stored record keeps the recipe default, `solid`.
