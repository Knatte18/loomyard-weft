## Goal

```markdown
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

## Rules (operator, 2026-12-15)

- `motif` is for building something new whose scope needs real planning.
  A bug fix, or an enhancement inside frames and patterns the code already has, runs `darn` without a `motif` first.
- `arras` runs only after a `motif`: every `arras` task builds from a stored decision record (a Sketch).
- Raddle chooses `arras` for a part only when the part cannot be cut into at most four chained `darn` parts.
  The part's `cost_line` says why it cannot, and the raddle checks refuse an `arras` part whose `cost_line` gives no reason.
- Every part raddle files from a Sketch runs with the profile `light`, `darn` and `arras` alike:
  the Discussion already reviewed its design, so the extra review `solid` buys is spent twice.

## Change

- The raddle template states the rules above, and raddle's checks refuse a part with any profile but `light`.
- A discussed task with no profile resolves to `light`, not the recipe default.
- A task with recipe `arras` and no stored record is refused at release and at run start, with a way forward naming `motif`.
- The motif line under Recipes in `internal/heddleengine/board-policy.md` says `motif` is for new building that needs planning,
  never for a bug fix or a light enhancement inside existing frames.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): Sketch parts crossing a trust or process boundary keep solid

Decision: Every part raddle files from a Sketch runs light, except an arras part whose change crosses a trust or process boundary, such as tenting, the broker, release or the farm: that part takes solid, and its cost_line names the boundary. Raddle's checks accept light, or solid with a named boundary, on an arras part, and only light on a darn part.

Rationale: Operator, 2026-12-15, after docs/research/arras-second-plan-review-worth.md: all eight high-impact catches of a second plan round came from tent, broker, release and farm runs.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - merge-danger-door-blast-understated (class consistency, severity MEDIUM, open in rounds 1)
  - template-keeps-refused-profiles (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
