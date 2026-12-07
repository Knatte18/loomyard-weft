```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the nudge fix's change set.

**LOW**: the `NudgeState` doc comment (`internal/dobbyengine/nudge.go`, "A row visit gets at most one nudge: a later stall at the same visit goes on at once with this nudge's outcome") no longer holds in every case.

- **Evidence:** with `EndedAt` gone, a nudge whose stall disappeared before hand-on keeps `HandedAt` zero. A later stall at the same visit, such as an overrun chase that falls due inside the ten minutes, takes the `if nudge.HandedAt.IsZero()` path in `nudgeFirst` and returns `waiting` until `nudgeReplyWait` has passed.
- **Proposed change:** word it as "goes on with this nudge's outcome, once its wait has ended". `doc.go` and `docs/overview.md` say "goes on at its chase with that nudge's outcome", which has the same gap in a milder form.

I found no other disagreement in the places I checked.

Tool calls:
1. One grep over `contracts`, the dobby and event packages and `docs/overview.md` for stale "stall ended", `EndedAt`, `[dobby nudge]` and `lym-settle` wording, to find twins my context had not shown.
