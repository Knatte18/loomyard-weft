# lym reads a nudge reply itself instead of a piecer reading the creel journal

`nudge-reply-read-by-lym` · Task · enhancement, dobby, creel · running · Code-Burler-Review

## What was seen (2026-12-07)

A piecer sent to a stalled run nudges its agent with lym creel post and then reads lym creel log for the reply, spending an agent on a lookup. overrun-chase-live-gate stopped the reported case from sending a piecer at all, and left this part out.

## Idea

A lym-side nudge-and-await step in the dobby or the piecer verbs: lym posts the nudge, waits a bound, and reads and judges the reply itself.