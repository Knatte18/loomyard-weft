# Weaver: Sonnet ladder, DAG batches, slim prompts, journal reads

Weaver now runs on Sonnet, and a Sonnet session has room for more than one card.
Batches can therefore hold several cards, which share one cold start, one prompt and one round of code reads.
This change also trims what each batch session reads and tests.
The `docs/research/weaver-bench-revised.md` bench motivates it:
Haiku was slower than `sonnet[medium]` and had three times the blocking findings.
On `sonnet[medium]`, one card per batch cost 24% more than Webster.
Plan, rules and run records took 37k of each batch's peak context, and test runs took a quarter to a third of each row.

## What changes

- **Ladder.** The shipped `weaver.ladder` is `sonnet[medium]`, then `opus[medium]`.
  The template comment no longer argues for Haiku.
- **Dependency-graph batching.** `internal/batcher` gains the `dag` batchifier kind and a `dag` profile in its template.
  The profile has a 200000 budget, at most 6 cards, and cold-session start coefficients.
  `weaver.batch_profile` now names that profile.
  A batch may hold cards that are not adjacent in the plan, but no card ever runs in an earlier batch than a card it depends on.
  A dependency is one of the following:
  a shared ref that `planparser.DependencyEdge` accepts, a rename or delete cover, or a C# re-sign.
  Every edge runs from an earlier card to a later one, so plan order is always a valid order.
  Cards that share target files or directories are grouped first.
  A batch keeps plan order, the cover and re-sign pairs never share a batch,
  and the cost estimator bounds a batch of two or more cards.
  The cost kind's profile validation is shared with the new kind unchanged.
- **Slim batch prompt.** `RenderBatchPrompt` renders only the slice of the plan and run records that the batch's cards need:
  - each card's text and Card Index entry;
  - the run journal;
  - the plan's Shared Decisions and Rename mechanic;
  - the Card Index entries of the cards whose targets the batch's cards use;
  - the decision record's decisions the cards cite by `D<n>`, followed by every added-after-Discussion entry.

  The session no longer reads `00-overview.md`, the card files or the whole decision record.
  It reads the record only when a card and a decision conflict.
  `discussionparser.DecisionTexts` is the new reader of a decision's text by id.
- **Journal reads.** The batch report takes an optional `reads:` list, `runplan.ReportRead`: a path, an optional line span, and what it holds.
  The parser refuses an entry without a path or a holds line.
  Weaver writes the list into the journal entry under `Reads:`, and the prompt tells later batches to read those spans directly.
- **Own-package batch gate.** A batch attempt's one gate entry is a `card` gate call over every card of the batch.
  That call runs the cards' own packages alone.
  The `batch` key's dependent packages and guard step, and `--main-packages` on the last batch, are gone from Weaver.
  The plan-level verify already runs them once after the last batch.
  The re-entry check runs that same one call.
  The prompt also has a card's `**Verify:**` line run after its card gate.

## Design decisions

- Dependency edges always point from the earlier card to the later one.
  This includes a card that reads what a later card writes.
  The graph therefore cannot cycle, and a plan that runs in plan order today still runs.
- A batch is named by its first card, as before.
  With non-adjacent cards, batch numbers no longer ascend through a run.
  The package doc states this.
- The `dag` profile's start coefficients, `orientation: 25000` and `batch_growth: 0`, are not measured.
  The template says so.
- The before-and-after measurements are not part of this change.
  The task asked for the start-of-batch context, the re-read tokens and the test time per batch, measured on one bench run.
  They are filed for a follow-up as the note `weaver-tuning-bench`:
  one Weaver bench run of this change on the bench's plan, compared with the `sonnet[medium]` Weaver row.
  Its figures are therefore not claimed here.
- Webster keeps the `batch` key, `--main-packages` and `runplan.RenderBatchGate`.
  Only Weaver's gates changed.

## Merge danger

**Door:** two-way
**Blast radius:** weaver
