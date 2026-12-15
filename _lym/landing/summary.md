# Arras only after motif and past four darns; Sketch parts run light

Landed `arras` runs with profile `solid` cost far more than `darn` runs: about $53 and 17 hours each, against $7 for `darn` with `light`.
Raddle chose `arras` too readily, and every `arras` part it filed took the recipe default, `solid`.
This change sets the ladder: `motif` is for new building that needs planning,
`arras` runs only from a motif's stored decision record and only when a part cannot run as at most four chained darns,
and every part filed from a Sketch runs `light`.

## What changes

- **Raddle checks** (`internal/raddleparser`): three new findings, run when a proposal is checked for approval and skipped at filing.
  - `profile-not-allowed`: a `darn` part whose profile is not `light`, or an `arras` part whose profile is neither `light` nor `solid`.
  - `profile-boundary-unnamed`: an `arras` part on `solid` whose `cost_line` names no boundary as `crosses the <name> boundary`.
  - `arras-unreasoned`: an `arras` part whose `cost_line` states no `not four darns: <why>`.

  The light and solid profile names reach the checks through two new `BoardContext` fields,
  filled from new `runprofile.LightProfile` and `runprofile.SolidProfile` constants, since the parser imports no config package.
- **Raddle template and proposal spec**: the template drops the loose "shares one interface" test for `arras`.
  It states that a bug fix or an enhancement inside existing frames is a `darn` part.
  It allows `arras` only past four chained darns, with the reason in the `cost_line`,
  and gives every part `light` except the boundary-crossing `arras` part.
  The spec documents the profile rule, the two cost-line phrases, the three checks and the filing skip.
- **Profile resolution** (`runprofile.Profiles.TaskProfile`): a discussed task that names no profile takes `light` when `light` holds a block for its recipe;
  any other task takes its recipe's default as before.
  Seed-Child's run settings, the account pick's first-session read, the run usage record, the beam dobby's driver-run match and the orch role requests resolve through it.
  `battenshed.RunSettings` carries the entry's `Discussed` flag for this.
- **Release refusal** (`internal/boardengine`): a board write that releases a task running `arras`, by its own recipe or the board's default,
  whose decision record is not stored is refused.
  The way forward makes it a `motif` run and releases it again.
  Raddle filings store each part's record in the same write before the check runs, so they still release.
- **Start refusals**: the batten start guard, loom's first-start refusal and the Record-Seed Stuck reason of a recipe with no Discussion row
  now name `motif` instead of `tapestry` as the run that discusses the work first.
- **Board policy**: the motif line says motif is for new building that needs planning, never a bug fix or light enhancement inside existing frames,
  and that `recipe: arras` is never set by hand.

## Design decisions

- An `arras` part whose change crosses a trust or process boundary, such as tenting, the broker, release or the farm, may keep `solid`.
  Its `cost_line` names the boundary.
  This follows the operator's later call, which overrides "every part light":
  the second-plan-round study found all of the high-impact catches on such runs.
- The checks read fixed phrases, `not four darns:` and `crosses the <name> boundary`, so a reason or a boundary is machine-checkable without judging prose.
- The new checks are skipped at filing, like the cost-line and part-count checks, so a proposal approved before this change still files.
- `TaskProfile` falls back to the recipe default when `light` holds no block for the recipe, so a hub that removed or narrowed `light` keeps a working profile instead of a Stuck seed.
- The batten start-guard integration test now releases its task before setting the `arras` recipe, since the board refuses releasing an `arras` task with no record;
  the start guard still refuses that run.
  A smoke test that follows the Record-Seed way forward now re-seeds as `motif`.

## Tests

Table rows cover each new raddle finding and its way-forward text,
the profile resolver's corners, the discussed-task seed settings, the usage record's resolved profile and the release refusal.

## Merge danger

**Door:** two-way
**Blast radius:** board
