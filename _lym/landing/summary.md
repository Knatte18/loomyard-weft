# Study how Claude Code's creator works today for ideas lym can use

Adds the report `docs/research/cherny-workflow-study.md` and its entry in the research index.
No code changes.

The report takes the habits Boris Cherny described in December 2026 and sets each against lym's code and this hub's config.
It finds five worth taking over, the best first:

1. A weekly job that fixes flaky tests.
   41 of the 493 landings since 2026-12-12 list a test that failed and passed on a second run, and nothing reads those lists back.
2. A written way to start and try the built program, for the evaluation of goal projects.
3. One page that states the threat model, now that sessions run without a tent.
4. A monthly check of docs against the code, and of the studies that stand open.
5. A trial of a shorter writer prompt, before anything is cut.

The report also lists what lym does already, and what was turned down with a reason each,
such as auto mode's second model, work in Claude's cloud and scheduled fuzzing.

## Design decisions

- The report builds on Cherny's own thread rather than the article that retells it.
  X refused the read, so the thread was read in a copy, and the report says so.
- His claims are marked as one person's account of his employer's product.
  A table says which of them something else supports.
- The report proposes and decides nothing: its status is `open`.

## Not run

- No test was run on the change; `cmd/lym/researchpreamble_test.go` is the one that checks the report's preamble and index entry.
- The costs of the proposals are estimates, and nothing was tried.

## Merge danger

**Door:** two-way
**Blast radius:** docs
