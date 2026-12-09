# Shrink the fix-code lens fan from four lenses to three

The `fix-code` fan forked four lenses per Code-Review fix round: `fix-code-correctness`, `fix-consistency`, `fix-proposal` and `fix-affected-set`.
The study `docs/research/lens-fan-overlap.md` found that `fix-affected-set` raised only 4 surviving findings alone over 32 fixer rounds, all LOW and none gating.
Three of the four were a twin left unchanged elsewhere, which `fix-consistency` already asks for.

The fan is now `fix-code-correctness`, `fix-code-consistency` and `fix-proposal`.

## What changes

- `internal/lenses/template.yaml` gains the lens `fix-code-consistency`, used by the `fix-code` fan alone.
  It joins the sibling-and-twin check of `fix-consistency` with the set re-run of `fix-affected-set`, worded for code: callers, tests, docs and cross-references.
- `fix-code` drops `fix-consistency` and `fix-affected-set` in favour of it.
- `fix-consistency` and `fix-affected-set` are unchanged: `fix-consistency` stays in the `fix-discussion` and `fix-plan` fans, and `fix-affected-set` in the `fix-plan` fan.
- `internal/lenses/config_test.go` expects 39 seeded lenses and a three-entry `fix-code` fan in the new order.
- `docs/research/lens-fan-overlap.md` moves to `status: acted-on` with the outcome that landed, and `docs/research/README.md` carries the same outcome.

## Design decisions

The merged lens keeps every check `fix-affected-set` makes: the per-finding re-run of the search, one tool call per finding, the coverage of every member rather than only those the review named, the most-severe-first fallback at the tool-call cap, and the closing list of unchecked findings.
The set premise is widened from "a set, tests, callers or sites under one key" to "a set, tests, callers, docs or sites under one key", and the closing list names the findings whose set was left unchecked.
No check was dropped to shorten the text, so the loss is bounded by the study's four LOW findings, about one every eight fixer rounds.

## Check by hand

Nothing beyond the unit test was run: the lens text is prompt content, and its effect shows only in later fixer rounds.

## Merge danger

**Door:** two-way
**Blast radius:** lenses
