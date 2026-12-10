---
round: 1
ledger:
  - key: research-outcome-missing-landing-slug
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: tier-timeout-unit-races-standin-record
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: aim-20s-target-not-shown-met
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: joinmargin-comment-wrong-reason
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: lym-only-heading-excludes-farm-rig-tests
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened five keys.

- The deep-analysis study's acted-on outcome has no landing slug. This is BLOCKING and is bound by PATTERN-research-preamble.
- The gatecli tier-timeout row's unit was cut to 1 s, which races the held stand-in's record. This is a MEDIUM design finding under PATTERN-test-speed. The fix reverses a choice the goal asked for, so it needs a fresh review.
- The 20 s tier1 aim is not shown met: the after calls took 23.8 s and 26.6 s at a load near 30. This is a decision for the parent.
- The joinMargin comment gives the wrong reason for the margin. This is a NIT.
- The `//lym:only` heading in PATTERN-test-speed no longer covers the farm-rig bullet beneath it. This is a NIT.

The branch already has commits that address the slug, the timeout unit, the joinMargin comment and the heading. Round 2 must confirm them.
