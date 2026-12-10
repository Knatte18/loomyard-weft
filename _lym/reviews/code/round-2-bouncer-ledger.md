---
round: 2
ledger:
  - key: research-outcome-missing-landing-slug
    rounds: [1]
    status: resolved
  - key: tier-timeout-unit-races-standin-record
    rounds: [1]
    status: resolved
  - key: aim-20s-target-not-shown-met
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: joinmargin-comment-wrong-reason
    rounds: [1]
    status: resolved
  - key: lym-only-heading-excludes-farm-rig-tests
    rounds: [1]
    status: resolved
---

Round 1 opened five keys. Round 2's fresh review confirms four of them resolved:

- The landing slug is now named in both the report preamble and the README outcome.
- The tier-timeout row keeps its 3 s unit.
- The joinMargin comment now gives the right reason.
- The `//lym:only` heading covers the farm-rig tests.

One key stays open, `aim-20s-target-not-shown-met`. It is a non-gating MEDIUM decision: the after calls took 23.8 s and 26.6 s, above the 20 s target.
Ruling `arbiter-r1-10b2e5` accepts the gap, and follow-up `ts-gatecli-task-followup-10b2e5` holds the re-measure.
Round 2 raised no new keys.
