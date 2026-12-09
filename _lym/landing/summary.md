# Shrink the fix-code lens fan to three lenses

The `fix-code` fan, which the Code-Review fixer forks one session per lens from, drops from four lenses to three.
The study `docs/research/lens-fan-overlap.md` found `fix-affected-set` raised only 4 surviving findings alone over 32 fixer rounds, all LOW and none gating.
Three of those four were a twin left unchanged elsewhere, the check `fix-consistency` makes.

## Changes

- `internal/lenses/template.yaml`: a new lens `fix-code-consistency` merges the two.
  It checks that every sibling caller, test, doc or cross-reference of the changed code still agrees with it and hunts for a twin left unchanged.
  It also keeps every check of `fix-affected-set`, word for word where it can:
  re-run each set finding's own search with one tool call per finding,
  check the fix covers every member and not only those the review named,
  and, over the tool-call cap, take the most severe findings first.
  Its list is each finding whose set it left unchecked.
  The `fix-code` fan becomes `fix-code-correctness`, `fix-code-consistency`, `fix-proposal`.
  `fix-consistency` and `fix-affected-set` are unchanged and stay in the plan and discussion fixer fans.
- `internal/lenses/config_test.go`: the template's lens count goes from 38 to 39 and the `fix-code` fan's expected order is the three lenses above.
  The new lens's set re-run sentences are pinned, so a later edit cannot drop one to shorten the text.
- `docs/research/lens-fan-overlap.md` and its index entry in `docs/research/README.md`: status `acted-on`, with the outcome stated.

## Design decisions

- The study's proposed text for the merged lens dropped the `fix-affected-set` clause about exceeding the tool-call cap, folding it into "most severe findings first".
  The new lens keeps that clause as `fix-affected-set` words it, and adds docs to the set kinds,
  so it drops none of the checks `fix-affected-set` makes for Code-Review.
- No other fan changes: the study's figures support no other cut.

## Merge danger

**Door:** two-way
**Blast radius:** lenses
