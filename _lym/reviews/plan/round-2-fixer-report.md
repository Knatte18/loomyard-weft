---
dispositions:
  - id: F12
    disposition: fixed
---

## Changes

- **F12** (fixed as proposed) — `_lym/plan/09-autonomy-module.md`, Intent, the relay paragraph.
  The drop condition now reads the log filtered by the original's id for an `unanswered` event, a `fell-back` event, or no event at all, with one line saying what each means.
  The sentence that matched creel's not-yours refusal is gone; the card now says the relay reads events and never matches creel's refusals, which are plain `fmt.Errorf` strings (`internal/creelengine/verbs.go:341`, `:344`).
  "Any other failure" now names a transient failure.
  Premise checked in code: `Store.Log` filters on `entry.ID` (`verbs.go:1164`), `expired` and `aged` fold into `p.injects` (`fold.go:504-509`), and `unanswered` is journaled with the message id (`chase.go:253`).
  The "no event at all" condition rests on retention dropping a message's log lines with it (`fold.go:958-991`, `prune`).
  A pool-gone original can still have later `marked` lines in the log, because `MarkHeld` marks it on every tick until it leaves the pool.
  The card states that bound: the relay retries until those lines also pass retention, and meanwhile new posts fall back to the orch.
  The unverified fact the review named is now stated in `_lym/plan/04-creel-fallback-sweep.md`: `eventFellBack` carries the post's id in `ID`, so `Store.Log` filtered by that id shows the move.
  No test changed, so there was nothing to red-check.
- Self-check F-a — card 9, the new bound sentence.
  It now says why the fallback covers a stuck module: posts that arrive after the stuck reply are neither forwarded nor in `Sent`, so step 3 never marks them and the sweep moves them once `FallbackAfter` passes.
  It no longer names the tick record, which plays no part in card 4's sweep rule.
- Self-check F-b — card 4: `eventMarked` now carries the marked id in `ID`, as its sibling `eventFellBack` does. Card 9's bound reads it.

## Self-check

- fix-consistency, F-a, MEDIUM: fixed. The bound sentence now names the real trigger (the post is unmarked).
- fix-consistency, F-b, LOW: fixed. Card 4 states the `ID` of `eventMarked`.
- fix-affected-set: no findings.
- fix-claims: no report (the fork stopped on an API error).
- fix-proposal: no report (the fork stopped on an API error).

## Disputed

None.

## Deferred

None.

## Rulings

None.
