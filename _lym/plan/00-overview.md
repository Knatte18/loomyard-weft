---
format: 5
approved: false
language: go
---

# Plan: mechanical checks over the raddle proposal

`raddle-stencil-tune` found 25 split faults that a mechanical check over Raddle-Write's proposal would stop, and listed them in `docs/research/raddle/raddle-stencil-tune.md`'s `### Mechanical checks`.
The decision adds those checks.
Each refuses the proposal back to the writer, naming the fault, through `raddleparser.Check`, which the `raddle` gate, `lym loom raddle-propose`, `lym loom raddle-approve` and Raddle-File's pre-filing check run.
The board-merge check is a refusal of `lym board merge` itself, since that merge runs after filing.

## Card Index

1 — bullet-cut-short — refuse a record criterion or risk bullet the record parser reads only in part
2 — part-size-checks — refuse a cost line that misstates the part's package sum, and a darn past 2,000 changed lines
3 — dependency-edge-checks — refuse an edge to a landed task and a missing edge to overlapping open or running work
4 — raddle-context-work — fill the check's board context with other splits' part packages and the in-flight runs' changed paths
5 — merge-keeps-filed-decisions — refuse a board merge of filed parts that leaves a decision id in no part's record

## Shared Decisions

- The decision's seven checks map onto the cards as follows:
  missing edge, card 3 with card 4's data; landed edge, card 3; cost line sum, card 2; whole bullet, card 1; darn cut, card 2; board merge, card 5.
  The slug check is built already: `cefa47e4e` added `slug-invalid`, which `Check` runs through `BoardContext.ValidateSlug`.
  `raddleBoardContext` sets that function, and Raddle-File's pre-filing check builds its context there, so a refused slug already fails before filing.
  No card adds to it.
- The second review seat the study describes is no part of this plan, as the decision says.
- Per the record's added decision, the plan builds against this branch's base and reads no later commit.
- Data the checks read is what lym holds.
  - Runs in flight are the board tasks holding a run status, with the changed paths `lym loom peers` reads.
  - Drafts and released tasks are open tasks the raddle store lists as filed.
    Their packages come from the filing Sketch's approved proposal in the store.
  - A task no raddle run filed carries no packages and is not checked, nor is a Sketch whose raddle run has filed nothing, which the stencil still has the writer name in a cost line.
  - A changed path falls in a package when its `path.Dir` equals the package path.
- `depends-missing` keeps the stencil's two allowed omissions through a new optional part key, `edges_left_out: [{slug, reason}]`.
  Those omissions are a few lines that merge by hand, and a task that removes what the part builds on.
  A listed slug with a reason that is not blank waives that one finding; the operator reads the reason before approval.
- `depends-landed` and `depends-missing` run only outside filing.
  Raddle-File files the proposal approval fixed, and already drops an edge gone from the board, so work that lands or starts after approval does not halt a filing.
- The darn cut is the stencil's figure, 2,000 changed lines, now exact: the stencil drops "about" for darns and keeps "about eight packages", which no check reads.
- A cost line states the part's size as `<N> changed lines`.
  It passes when any such figure in the line equals the sum of the part's package sizes, so the line may name other figures too.
- A bullet is cut short when the first non-blank line after the text `SectionBullets` reads lies inside the section and is indented.
  The detection sits in `internal/discussionparser`, the decision record's sole parser.
  `SectionBullets` itself is unchanged, so a part record's spliced text and every existing exact-match check read as before.
- The merge refusal reads decision ids through `discussionparser.DecisionIDs`.
  `boardengine` gains that import, and `discussionparser` imports only the standard library.
