```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims. I checked every bound, behaviour and code fact that the fix added or rewrote against the code at HEAD.

**MEDIUM**: D1 needs a seam change it doesn't state.
- **Changed text:** "A batched landing records its `landing`-class hub event first, and clears `landnotice`'s owed line only once that append succeeded; a failed append leaves the notice owed…"
- **Summary:** The dobby has no way today to learn whether a hub-event append succeeded, and D1 doesn't say that seam changes.
- **Evidence:** `internal/dobbyengine/events.go:20-24` defines `recordEvent(kind, slug, what string)` with no return value. It calls `d.deps.RecordEvents(hubevents.Draft{...})` and ignores any outcome, and a nil seam records nothing. `internal/hubevents/doc.go` (Appends) says a failed append is logged and never fails the caller. As written, the rule can't be carried out unless `Deps.RecordEvents` reports success back to the dobby. D1 should say the seam returns the append's error, which the dobby acts on without failing.

These claims hold:
- **D4, how the arbiter reads the cause:** it reads the escalation's cause from the circling records, as its stop does today (`internal/arbiterstop/arbiterstop.go:238`, through `shedadapters.PendingEscalationCause`).
- **D4, Harden-Bouncer's cap:** its cap reader reads `hardener.hard_max_bounces` on its own path (`internal/loomcli/hardenwiring.go`, `hardenHardCap`).
- **D4 Constraint:** the `--in-scope` cause check that D4 widens exists today (`internal/shedadapters/circling.go:119`).
- **D5:** today a landing halt is a reason string that `landingshed.HandsBack` sorts by prefix (`internal/landingshed/handback.go`). Each halt site D5 lists exists, the owner halt included (`internal/landingshed/finalize_owner.go:19`, `OwnerHaltPrefix`).
- **D9:** the intake agent's strand carries no slug, because `intakeagent.Spec` sets `Role` and no slug (`internal/intakeagent/agent.go:172-182`). `IsRunAgentSession` is false for a name with no slug (`internal/boardengine/taskguard.go:15-17`).
- **D1 rationale:** what it says about `hubevents` appends and replay matches `internal/hubevents/doc.go`.
- **Tier 0 in the acceptance bullets:** it matches the tiers the tests in the cited packages already require.

I created no throwaway repository.

Tool calls:
1. Read `recordEvent`, the owner-halt prefix sites and how the intake agent is launched, because my context didn't hold the dobby's event seam or the owner-halt routing.
2. Read how the `RecordEvents` seam is used and the intake agent's `Spec`, to confirm the seam returns nothing and the strand name has no slug.
