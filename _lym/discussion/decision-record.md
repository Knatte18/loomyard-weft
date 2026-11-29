## Goal

```markdown
## From note `weaver-ladder-sonnet-first`

### Seen

The bench `docs/research/weaver-bench-revised.md` found `haiku[medium]` slower than `sonnet[medium]` on model time alone, with three times the blocking findings;
its only gain was price.
The shipped default in `internal/weaverengine/template.yaml` leads the ladder with `haiku[medium]`, and its comment says why.

### Decision (operator, 2026-11-29)

Weaver stays, run on `sonnet[medium]`.
The shipped ladder becomes `sonnet[medium]`, then `opus[medium]`, and the template comment drops the Haiku reasoning.
The loomyard hub already sets this ladder in its own `weaver.yaml`.

## From note `weaver-dag-batching`

### Seen

`internal/batcher` has two batchifiers: `identity`, one card per batch, and `cost`,
which splits the card sequence into the fewest contiguous batches whose estimated peak context fits a budget.
Weaver runs `identity`, chosen for Haiku's 100k line (`docs/research/weaver-bench-revised.md`).
On `sonnet[medium]` one card per batch cost 24% more than Webster and 17% more than three-card batches,
since every batch pays its cold start, its plan and record reads and its code reads again.

### Idea (operator, 2026-11-29)

Weaver runs on Sonnet, which has no 100k limit, so batches hold several cards.
Batching is smart: a batch may hold cards that are not next to each other in the plan, as long as it breaks no edge of the card DAG.
Cards that touch the same files or packages go together, so the batch reads that code once.
A card joins a batch only when every card it depends on is in an earlier batch or in the same one, ordered before it there.
A context budget per batch still bounds it, around 200k on Sonnet, from the same estimate `cost` uses.

## From note `weaver-batch-reads-own-slice`

### Seen

The bench `docs/research/weaver-bench-revised.md` found every Haiku batch past 100k context,
with 37k of each batch's peak spent on plan, rules and run records before any code is read.
The batch stencil `weaver/weaver-template-batch.md` has each one-card batch read, under "Orient yourself before you touch anything",
the run journal in full, `_lym/plan/00-overview.md` in full (task framing, the whole Card Index, Shared Decisions, Rename mechanic),
the PATTERN background files it picks, and the whole decision record.
A card is already a near-atomic addition (operator, 2026-11-29), so most of that is about other cards.

### Idea

The batch prompt carries only what its card needs:
the card itself, the Shared Decisions and Rename mechanic, the Card Index lines of the cards its card `Uses:`,
and the decision record's decisions the card cites, with a pointer to the whole record for a conflict.
Weaver renders that slice into the prompt rather than telling the session to read whole files.
Measure the start-of-batch context before and after on one bench run.

## From note `weaver-journal-carries-reads`

### Seen

The bench `docs/research/weaver-bench-revised.md` measured file reads that hit a file an earlier batch had already read:
336k to 381k tokens in the Haiku runs and 85k in the `sonnet[medium]` run, over nine one-card batches.
The run journal carries only what earlier batches struggled with and what later ones must keep in mind.

### Idea

A batch's report adds to the journal the files and spans it found its cards needed, with one line on what each holds.
The next batch reads those spans directly instead of searching and reading whole files again.
Measure re-read tokens before and after on one bench run.

## From note `weaver-batch-tests-own-packages`

### Seen

The bench `docs/research/weaver-bench-revised.md` found test runs a quarter to a third of each Weaver row, whatever the model.
Each batch runs its gate, and a call ending with `--main-packages` also runs the module's main packages,
which the plan-level verify runs again after the last batch.

### Idea

A batch's gate runs only the packages its cards change, and the tests its cards name; the main packages and the wider tiers run once, at the plan-level verify.
Measure test time per batch before and after on one bench run.

```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - bench-measurements-not-made (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
