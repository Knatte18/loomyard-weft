```yaml
lens: fix-proposal
outcome: reported
```

The fix-proposal lens checked the proposal behind F1, the only finding fixed as proposed.

**LOW: an old wait carried by a draft that stopped qualifying sets the cap off early and splits a batch for one tick.**
- **Changed text:** `dueOffers` in `internal/autonomyengine/release.go`, and the matching "Once one offer has waited offerWaitCap…" sentences in the `offerDrafts` doc, `doc.go`, `mailbox.go`, `docs/overview.md` and the summary.
- **Case:**
  1. Draft A starts waiting at 10:00. At 10:05 its level reads halts, so it drops out of the plan.
  2. `offerDrafts` keeps `record.Pending[A]` with Since 10:00, because it still names a draft and is not parked (the `!planned[slug] && namesDraft && !underPark` loop).
  3. Drafts B and C are written at 10:31 and 10:37.
  4. At 10:41 A's level reads full again with an unchanged fingerprint. A's wait is 41m, past the 30m cap, so `capped` is true. `due` becomes A and B (B has waited 10m); C is held back.
  5. Under the ruling's intent, "together once none has changed", A, B and C would go out together at 10:47.
- **Effect:** the time A spent not qualifying counts as waiting. That splits B from C, which is the split the ruling removes.
- **Scope:** it lasts one tick (A leaves the wait once mailed) and takes a level flap that outlasts the cap. That is a narrow case, but the docs' "once one offer has waited offerWaitCap" does not hold for it.
- **Evidence:** `release.go` `offerDrafts`: `pending, found := record.Pending[unit.Slug]` keeps the old Since when the fingerprint matches. `dueOffers`: `capped = capped || wait >= offerWaitCap` counts that wait.
- **One possible remedy:** restart a pending entry's Since when its unit comes back into the plan after an unplanned tick. Weigh that against the doc's "its wait is not started again".

Nothing else was found against the proposal. The kind stencils under `contracts/stencils/autonomy/` say nothing about the wait's timing, so no stencil was left stale.

I created no throwaway repositories.

Tool calls:
- One grep of `contracts/stencils/autonomy/` for wait or window wording, to check for a stale twin outside the files the review named. My context did not hold those stencils.
