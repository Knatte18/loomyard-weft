---
round: 1
focus:
  - "apierrorretry.go takeAPIErrorLimit: after limitWaits, does beginHeldWait(watch.offset) leave the API-error watch (pending, errors, handledOffset) consistent so the same turn end is not counted again or re-handled on the next tick, and is the usage-limit wait re-sent exactly once at the reset?"
  - "apierrorretry.go boundAPIErrorStall: the limit is read at apiErrorRetryBackoff and again before acting. Does the ordering with the resent cases keep the old behaviour for non-limit stalls, including a re-sent turn's new failure, and is limitRead reset wherever a new turn end is read?"
  - "accountrelaunch.go switchAccountAtLimit with a synthetic heldTurnEnd (raw and offset only): does it need any other heldTurnEnd field, and does its pending/errors decrement behave correctly when the stall was handed over by the watch itself, including the limitSwitched and finished paths?"
  - "A limit no switch takes leaves the stall standing: does that path run on every tick, and does limited=true stop later re-sends or ends as the doc comment says?"
  - "usagelimitwait_test.go and apierrorretry_test.go: do the changed and new tests still check what they say, and do they cover the changed path (watch hand-over, late-landing limit entry, switch versus wait)?"
  - "docs/overview.md, docs/research/README.md, docs/research/stall-watch-holes.md, doc.go and the file header comment: do the wording and claims match the code, and does the diff stay inside the goal's scope?"
---

Seed focus for round 1 on the usage-limit hand-over from the API-error stall bound.
