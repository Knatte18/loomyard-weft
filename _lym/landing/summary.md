# Price the 5.6 models and record whole session spans

Session costs and launch estimates were wrong or missing in four places, and each is fixed.

- **Prices:** `claude-opus-5-6` and `claude-sonnet-5-6` had no price, so their sessions counted as unknown cost.
  Both now have rows, and the Sonnet 5.5 cache read is $0.10 per million tokens instead of $0.20.
  All three rows match Anthropic's price page as read on 2026-12-22.
- **Unpriced models:** `lym report cost` now gives one warning per model with sessions of unknown cost.
  It stands in the JSON as `warnings` and near the top of the markdown.
- **Webster's sessions:** in a hub, webster's runner now records each ended session and its span,
  and its launches take an expected time from the session history, as the other runners do.
- **Resumed sessions:** a session that a later run resumes now keeps its first start,
  so its usage record and its span cover the time before the resume.

## Design decisions

- The first start is a new optional field, `sessionStartedAt`, in the run record `run.json`.
  `createdAt` stays the run's own time, because the newest run of a role is picked by it
  and an old value there could select the run that was set aside.
- A resumed session's span includes the gap between its interruption and its resume.
  A long gap makes that one span long; the estimate is a median, which dampens it.
- A session that starts fresh inside a resumed run drops the old session's start.
- The warning says the cost is unknown and asks for a check of the price table.
  The usage records do not say whether a price or a transcript was missing.
- The warnings cover landed runs, as the report's split by model does.
- Webster's standalone mode belongs to no hub and still records nothing.

## Check by hand

- The tests were compiled and vetted but not run while this was written.
- Sessions already recorded keep their old cost and span; nothing is priced again.
- `claude-fable-5-2` is on the price page but still has no row, since only the 5.6 models were asked for.
  Its sessions show up in the new warning.

## Merge danger

**Door:** two-way
**Blast radius:** costs
