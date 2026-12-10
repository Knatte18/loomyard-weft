---
round: 1
ledger:
  - key: prune-wait-not-extracted
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: summary-overstates-d3-d4-carried
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: runshub-start-states-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pushparent-doc-dropped-no-landing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so there is no prior ledger.

- prune-wait-not-extracted (F1): The Backstop-then-Prune order of step 1b2a in finalize.go is not extracted into a pure landingshed function with tier0 rows, though Delivers and Exports name it. The cut real-git phase was the only test of that order. This is marked design-wrong because the fix adds a new decision shape, and the review itself is unsure that a natural shape exists. A parent ruling that accepts the gap is the other way to settle it.
- summary-overstates-d3-d4-carried (F2): `_lym/landing/summary.md` says it carries D4 in full, but the prune wait is not extracted. The wording has to follow however F1 is settled.
- runshub-start-states-doc-stale (F3): The runsHubStartStates doc claims to list every landing-test start state, but the queue flow templates go through newRegisteredRunsFixture and skip that list.
- pushparent-doc-dropped-no-landing (F4): The shortened pushParent doc no longer says that a nil LandLocally, or PushSkipped, records no landing.
