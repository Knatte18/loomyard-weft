```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set against its surroundings.

**Findings**

1. **MEDIUM**: `internal/shedadapters/bouncerdecision.go` `decideVerbs`, the new `- none: … report back to your parent session without resuming` line. The surrounding text that embeds it was left unchanged and now contradicts it.
   - `answerRoute` leads into it with "then record the segment's outcome with exactly one of:" on both the open-scope and closed-scope routes.
   - `contracts/stencils/bouncer/bouncer-fragment-decision.md` follows `{{.decide_verbs}}` with "Then resume the run with `lym loom resume`."
   - A marked decision-cause brief therefore says both to resume and not to resume.

2. **LOW**: the new `bouncer-fragment-decide-operator.md` and the `- none` line, against `contracts/stencils/loom/loom-template-arbiter.md:82`, "Its decide options still name the verbs that close the segment."
   - A marked brief now names no verb.
   - The arbiter can still receive one: the summary says "a level lowered after the escalation sends the round to the arbiter again". That is the operator's own first way forward (lower the level, then accept).
   - The arbiter then reads "Run no circling verb … report back to your parent session" in a brief written for the full level.

3. **LOW**: the `BouncerConfig.HardCap` doc at `internal/shedadapters/bouncer.go:168` still says "every escalation there offers only accept". A marked round now offers no accept. The `BouncerFragmentDecideCapped` comment in `contracts/stencils/stencils.go` has the same gap: it says it applies to any round at or past the hard cap, but a marked round takes the operator fragment.

4. **LOW**: `internal/shedadapters/doc.go:197-198`, the `ScopeClosed` paragraph, still says "Its decision escalation names that ruling and a board note in place of a decision-record entry." The F6 change updated the `BouncerConfig.ScopeClosed` field doc, the notice and the Reason to keep the bug-entry exception, but not this twin.

Tool calls (1 of 6):
- One grep over `internal/shedadapters/doc.go`, `bouncer.go`, the contracts and docs for accept-only, decide-options and hard-cap wording; my context held only parts of `doc.go` and the arbiter stencil.

No throwaway repositories created.
