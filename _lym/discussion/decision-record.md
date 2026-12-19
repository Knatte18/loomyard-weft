## Goal

```markdown
## What is wrong

The run relay's answerer (`contracts/stencils/autonomy/autonomy-answerer.md`) never records a decision.
A question that asks the parent to record one therefore always escalates to the orch,
even when the run's records already settle the answer.
The run holds until the orch reads, records and replies.

Seen on 2026-12-19 alone:

- `bench-tier-times-neve-septim`: the record's Calls lacked `--all` while its Question asks for the whole tree.
  The answerer confirmed the contradiction in the code and still escalated, since adding `--all` changes the recorded calls.
- `tent-local-tcp-blocks-vstest`: a `No test seam` for a fix in policy data that the red-first overlay never swaps.
  The answerer checked the diff touched no non-test Go file and still escalated.

## Change

Give the answerer's verdict a third value, `decide`, beside `answer` and `escalate`.
It carries a decision's title, decision and rationale, and the record lines it rests on.
lym, not the answerer, records it with `lym loom decision add <slug> --by answerer` and posts the answer to the asker,
so the answerer's launch stays read-only.

The answerer may give `decide` only when the decision follows from the entry or the record:
it resolves a contradiction inside them toward their stated Question or Goal,
or it records a `No test seam` whose reason the answerer confirmed in the run's diff.
It still escalates a design choice the records leave open, a widening of scope, a view across runs or machines,
an operator-only step, and doubt, as now.

The orch gets a line for each decision the answerer records, in the relay report batch, never a wake.

## Not in scope

Arbiter rules and the red-first gate are unchanged; `red-first-prose-only-pass` covers prose-only fixes.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - answerer-chain-read-refusal-way-forward (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
