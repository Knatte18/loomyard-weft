# Overrun chase sends a piecer while the run waits on a live gate

`overrun-chase-live-gate` · Task · bug, dobby · running · Code-Burler-Review

## What was seen (2026-12-07)

Run `area-outside-needs-survey` passed its 60-minute Darn-Write bound while its writer waited on a live tier3 gate test, a long walk its task asks for.
The dobby chased it as an overrun and sent a piecer.
The piecer nudged the busy agent over creel and then read the creel journal for a reply,
a lookup lym can make without an agent, and escalated with "wait" as its recommendation.
The operator found it odd that an agent was spent on this (operator, 2026-12-07).

## Idea

- The overrun chase counts a live gate process owned by the run, or an agent mid-turn, as progress, and sends no piecer while it lasts.
- Where a nudge's reply decides the next step, lym reads the reply itself instead of an agent reading the journal.
