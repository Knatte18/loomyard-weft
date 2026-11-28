# Raddle files plan-needing parts as jacquard, not tapestry

A part raddle splits from a Sketch is filed with its decision record and marked discussed.
A part that needs a plan should therefore run `jacquard`, which builds from that record,
not `tapestry`, which also runs the `Motif` block's Discussion.

## What changes

- A raddle proposal part names `jacquard` or `darn`.
  `raddleparser.RecipeJacquard` replaces `raddleparser.RecipeTapestry`.
- A part naming `tapestry` is a `recipe-invalid` finding.
  Its detail now says why, names `jacquard` and gives the way forward.
- The profiles offered for a part are those holding a `jacquard` or `darn` block,
  so a plan-needing part's profile needs a `jacquard` block.
- The raddle stencil, proposal spec (its example included), review rubric and `ly` board-policy skill
  name `jacquard` as the part recipe.
- The heddle glossary and the weaving glossary gain `jacquard`, and `tapestry` is described as motif followed by jacquard.
- `docs/overview.md` now says that `tapestry` runs the `Motif` block and then the `Jacquard` block.
  It says `jacquard` is for an entry with a stored decision record, running tapestry's rows after Discussion,
  and that raddle files each part under `jacquard` or `darn`.
- Its `Seed-Child` text no longer limits an entry's `recipe` to `tapestry`, `darn` or empty:
  any recipe the task worktree's `lym loom start` bootstraps is accepted, `jacquard` included.
  This corrects the documentation; batten's behaviour is unchanged by this diff.
- `docs/overview.md`, the orch role files, the landing and status specs and several Go comments
  add `jacquard` where they list task-run recipes.
- Tests cover the refused `tapestry` part and that a filed part keeps `jacquard` while a filed project has no recipe.

## Design notes

- The proposal shape named `tapestry` keeps its name.
  Only the part recipe vocabulary changes.
- A proposal approved before this change that has a `tapestry` part fails the check when it is filed.
  Its part has to be rewritten to `jacquard` and the proposal approved again.

## To do by hand after landing

This change does not add the `jacq` nickname.
Once it has landed, add this line to the `nicknames` entry with `lym heddle set`:

`- Read "jacq" as the jacquard recipe: tapestry's rows after Discussion, run on an entry with a stored decision record.`

## Merge danger

**Door:** two-way
**Blast radius:** raddle
