# Bench the revised Weaver, one card per batch on Haiku, against Webster

`weaver-bench-revised` · Note · research, weaver, webster

Depends on: [`weaver-batch-profile`](design-weaver-batch-profile.md)

## Seen

The bench of 2026-11-28 (`docs/research/weaver/bench-2026-11-28/report.md`) ran one plan, board-viewer-server, and was ended there on the operator's word.
Weaver took 114m29s and $11.39 against Webster's 97m20s and $12.28, with batches grown up to 401k on Sonnet.

## Idea

Once Weaver runs one card per batch on a Haiku-led ladder, bench it again against Webster on the same plan the first bench ran (operator, 2026-11-28).
Haiku's speed and cost depend much on its effort level (operator, 2026-11-28), so the bench names the effort of the ladder's first rung.
Run it as darn docs, capped at one plan, one Webster run and two Weaver runs, `haiku[low]` and `haiku[medium]` as the first rung, no repeats.
Report wall time, dollars, review findings, ladder climbs and gate runs per card, beside the first bench's numbers.
