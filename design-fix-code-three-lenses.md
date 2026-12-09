# Shrink the fix-code lens fan from four lenses to three

`fix-code-three-lenses` · Task · enhancement, lenses, burler · running · Code-Burler-Review

## What was seen

The study `docs/research/lens-fan-overlap.md` read one week of lens findings per fan.
`fix-code` is the one fan its figures let shrink, from four lenses to three:
`fix-affected-set` raised 4 surviving findings alone over 32 Code-Review fixer rounds, all LOW and none gating,
and three of the four were a twin left unchanged elsewhere, which `fix-consistency` already asks for.

## The change

Build the study's proposal in its section `fix-code`:

- A new lens `fix-code-consistency`, for Code-Review alone, takes over the set re-run of `fix-affected-set`.
  The study gives its text.
- The `fix-code` fan becomes `fix-code-correctness`, `fix-code-consistency` and `fix-proposal`.
- `fix-consistency` and `fix-affected-set` stay as they are for the plan and discussion fixers.

The lens set lives in `internal/lenses/template.yaml`.
Update the docs and tests that name the `fix-code` fan's lenses, and set the study's `status` and `outcome` to what landed.

## Quality (operator, 2026-12-09)

The cut is wanted only if it costs no noticeable quality.
The study bounds the loss at the four LOW findings `fix-affected-set` raised alone, about one every eight fixer rounds.
Make sure the merged lens's text keeps every check `fix-affected-set` makes for Code-Review,
so a set's members are re-searched as before; drop none of them to shorten it.
