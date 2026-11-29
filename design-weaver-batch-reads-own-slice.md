# A Weaver batch reads only its own slice of the plan and record

`weaver-batch-reads-own-slice` · Note · enhancement, weaver, stencil

## Seen

The bench `docs/research/weaver-bench-revised.md` found every Haiku batch past 100k context,
with 37k of each batch's peak spent on plan, rules and run records before any code is read.
The batch stencil `weaver/weaver-template-batch.md` has each one-card batch read, under "Orient yourself before you touch anything",
the run journal in full, `_lym/plan/00-overview.md` in full (task framing, the whole Card Index, Shared Decisions, Rename mechanic),
the PATTERN background files it picks, and the whole decision record.
A card is already a near-atomic addition (operator, 2026-11-29), so most of that is about other cards.

## Idea

The batch prompt carries only what its card needs:
the card itself, the Shared Decisions and Rename mechanic, the Card Index lines of the cards its card `Uses:`,
and the decision record's decisions the card cites, with a pointer to the whole record for a conflict.
Weaver renders that slice into the prompt rather than telling the session to read whole files.
Measure the start-of-batch context before and after on one bench run.
