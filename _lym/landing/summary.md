# Admit jacquard in batten and reports, and cost discussed runs under it

A jacquard run plans, builds and lands from a stored decision record,
but several closed recipe lists named tapestry without it.
This change adds jacquard to those lists.

- Batten admits `jacquard` as a child recipe, and its unsupported-recipe refusal offers it.
- `lym report` selects finished jacquard runs and gives them a phase table:
  tapestry's without the Discussion and Motif row families.
- In both the tapestry and jacquard phase tables, the Jacquard block row and Record-Seed count under setup, Preflight's phase.
- `tools/tokencount` counts finished jacquard runs in its default selection.
- The arbiter's description of a run whose recipe plans without a Discussion row says it is driven from its stored decision record,
  not from discussion.
- `lym report cost` counts a tapestry run with `stored_record` true in the jacquard cell of its profile.
  The raddle proposal spec says a tapestry part's cost rests on that cell, and its example does the same.
- The overview and the `reportengine` docs name the recipes the reports cover.

## Design decisions

- Tapestry runs that started from a stored record walked jacquard's rows.
  Counting them under tapestry would leave the jacquard cells short of runs that measure the same work.
- Only the cost-cell key changes.
  Run reports and phase tables keep the recipe the run's seed names.
- The key is computed when the report is read, so runs already archived move to the jacquard cell too.
  The tapestry cell with `stored_record` true is left empty.
- Two rare cases are accepted as counted under jacquard although they ran Discussion:
  - a tapestry run of an entry flagged discussed whose record file was missing;
  - a jacquard run re-seeded as tapestry after Record-Seed reported Stuck, which keeps its first usage record.
- The fallbacks for a run with no seed stay tapestry.

## Merge danger

**Door:** two-way
**Blast radius:** report
