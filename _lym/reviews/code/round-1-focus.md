---
round: 1
focus:
  - "forecast.go orchWeekRate: the doc says the whole log counts, but samples are pruned at claude.pacing.rate_span (default 1h, at most 24h) against a 168h window. Settle whether the rate is measured over the span the doc and the 'hours no orch ran count as zero' claim describe, and what 'now - period[0].At' covers when the log is short."
  - "forecast.go orchWeekRate edge cases: an empty period (period[0] index) when minimumActive is 0 or tiny, now equal to period[0].At (division by zero or Inf rate), a sample with a missing seven-day window in the later or earlier sample, and the one-point fallback when the window never rose. Settle whether each is guarded and whether the guard is tested."
  - "Reserve semantics against the decision record's Goal (a floor or cap, not the sole rule): orchReserveLimit takes max(orch_reserve, 100 - need). Settle whether the floor reading matches the Goal, whether the pick order, reservation, usage-limit switch and run start all read the same limit, and whether any call site still reads pacing.orchReserve directly (grep for orchReserve across the package, including show accounts)."
  - "Docs, doc.go, template.yaml, PacingConfig comment and the ShowAccounts line against the code: do they all say the same thing about the rate (orch share of the rise, per wall-time hour), the floor, and the no-rate fallback? Check comment conventions and the repository's wording rules on the changed prose."
  - "pickorder_test.go TestHoldOrchReserve: do the cases pin the behaviours the names claim (for example the 'ran under the minimum' and 'earlier week' cases), is the arithmetic of each held/not-held expectation actually reached by the stated numbers, and is there a case for the changed refusal text or ShowAccounts output? Judge test economy."
  - "Commit messages and any departure from the decision record: the record's Scope, Decisions and Acceptance sections are empty, so check the diff's scope against its Goal only and whether the commits explain the choices they made (share by orch count among active launches, one-point tick)."
---

Seed focus for round 1, set from reading the diff and the decision record.
