```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check, through the fix-code-correctness lens, the F1 change to `dueOffers`, `offerDrafts`, `offerWaitCap` and `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull`.

no findings

I traced these cases:
- **`dueOffers` with nothing waiting:** `quiet` stays true and the loop returns nil, so nothing is mailed.
- **Quiet case, from the test's first offer:** at 10:14, draft is at 10:04 and blocked and lone are at 10:00. Every wait is at least 10m, so `quiet` is true and every unit is due in store order: draft, blocked, lone. At 10:10, draft has waited 6m, so `quiet` is false. No wait has reached 30m, so `capped` is false and nil is returned.
- **Cap case:** calm has stood since T and keen was last rewritten at T+28m. At T+30m calm's 30m wait sets `capped`, keen's 2m wait clears `quiet`, and only calm passes the own-wait filter. A unit that sets `capped` has waited at least `offerQuietWindow`, so it is always among the due.
- **Failure paths:**
  - A unit whose fingerprint fails never enters `unoffered`, so it does not affect `quiet` or `capped`.
  - When `offer` fails, nothing is mailed and `waiting` keeps each `Since`, so the next tick sees the same waits with no new wait started.
  - A unit `offer` drops as released stays in `waiting` and leaves the record on a later tick through the plan, as before.
- **Callers:** `dueOffers` has a single caller, and `due` is now scoped to its `if`, with no other use in `offerDrafts`. `OfferWaitCap` is only added to the test exports. `module_quiet_test.go` starts every wait at the same tick one window back, so `quiet` holds and its behaviour is unchanged. The tier-1 gate passed all 28 tests.
- **Tests fail with the defect in place:** the parent's red-checks failed the test with the together rule removed and with the cap removed, as the gate output in context shows.

I made no further tool calls and created no throwaway repositories.
