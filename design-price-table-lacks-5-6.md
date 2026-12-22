# The price table lacks Opus 5.6 and Sonnet 5.6, and has the Sonnet 5.5 cache read wrong

`price-table-lacks-5-6` · Note · bug, claude, shuttle

## What was seen

The price table in `internal/shuttleengine/claudeengine/pricing.go` has no row for `claude-opus-5-6` or `claude-sonnet-5-6`,
although the `opus` and `sonnet` aliases already run those models.
Its `claude-sonnet-5-5` row gives a cache read as 0.20 dollars per million tokens, and Anthropic's price page says 0.10.

The two 5.6 bench reports had to compute their costs from the price page by hand.

## Idea

Add rows for the two 5.6 models and correct the Sonnet 5.5 cache read, each checked against Anthropic's price page.
Prices read on 2026-12-22, in dollars per million tokens:

| Model | Input | 1-hour cache write | Cache read | Output |
| --- | --- | --- | --- | --- |
| Opus 5.6 | 4 | 8 | 0.20 | 20 |
| Sonnet 5.6 | 2 | 4 | 0.10 | 10 |

A model the table lacks should also show up as a visible warning where costs are reported, since a new model arrives through an alias with no change here.
