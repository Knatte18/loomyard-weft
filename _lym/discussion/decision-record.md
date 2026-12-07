## Goal

```markdown
## What was seen (2026-12-07)

Under full autonomy the orch got two kinds of mail it had nothing to do with.

- **Stale draft offers.** The orch promoted six notes and released each task at once with `lym board set-status`.
  The autonomy module still mailed a `draft-offer` for each, and for their projects, after the release:
  each offer named a task that was no longer a draft.
- **Run posts for an agent that waits on purpose.** The writer of `pyt-septim-farm-trial` asked the orch for another hub's results,
  got the answer "wait, I will forward them", and ended its turns while waiting.
  Each turn end without output files became a LOOM shuttle notice, and the module mailed it to the orch as a `run-post`
  with "settle this yourself", three times, though the orch had nothing to settle.
- **A piecer before the nudge.** `nudge-reply-read-by-lym` has the dobby nudge the agent of an idle or row-overrun stall
  and read the reply in Go before a piecer takes the chase.
  At full, the quiet run notice of the same idle episode opens before the idle stall and is still offered to a piecer,
  which may nudge the agent and read the creel journal as before.

## Work

- The module checks a draft offer against the board as it mails it, and drops an offer whose task is no longer a draft
  or whose project has no draft member left.
- A held agent whose last expected reply from its parent told it to wait, and that has no new question,
  is not mailed to the orch again as a run post: the module records it as batched,
  and it reaches the orch only when the wait outlasts a bound or the agent posts again.
- The quiet run notice of a run whose idle stall the dobby nudge will take is left to that nudge,
  so an idle episode spends no piecer until the nudge has gone unheeded.
- One broad test covers the first two: a released draft yields no offer, and a held waiting agent yields no orch mail within the bound.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - draft-offer-line-and-fingerprint-from-stale-read (class design, severity MEDIUM, open in rounds 1)
  - every-relayed-answer-starts-wait (class decision, severity MEDIUM, open in rounds 1)
  - quiet-notice-not-nudged-case-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-382c4d -->
- Ruled by arbiter on 2026-12-07, on finding F2, at round 1 at Code-Bouncer of run autonomy-mail-noise: Keep the change. Any answer the module relays to an agent's question, from the orch or from the answerer, starts that agent's wait. heldWaitBound, a post of the agent's own, the run leaving the dobby, or a level that does not give lym the item ends the wait, and the module reads no answer's words.
<!-- /lym:ruling arbiter-r1-382c4d -->

<!-- lym:ruling parent-805d05 -->
- Ruled by parent on 2026-12-07, on finding F2: Narrower reading, option (a) without word parsing: start a held-turn wait only for an answer the orch relays through relay, never for the answerer relayAnswer path; an orch relay followed by silence counts as a wait, bounded by heldWaitBound
<!-- /lym:ruling parent-805d05 -->
