```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I checked everything outside the touched lines that calls, reads, asserts or describes it.

**Per-change affected set**

1. **`piecerVerbs` nudge wording now takes `%[3]s`, and `startPiecer` passes `nudgeWait`.**
   - Covered: `startPiecer` is the only formatter of `verb.how` (`piecer.go:336`). The other verbs ignore the extra argument, since Go's `Sprintf` with explicit indexes does not complain about an unused trailing argument.
   - Covered: `TestPiecer_RunNotice` asserts the new string (`piecer_test.go:312-317`).
   - Covered: no other test, doc or stencil quotes the old `lym creel post <agent>` (the grep found nothing).
   - Not covered: PATTERN-daemon-wakeups' keep-warm cap rule (finding 1).
   - Covered: `docs/overview.md:2286` and `:2429` say only "a creel nudge" and stay true.
   - Not covered: `docs/overview.md:2279-2293` says nothing of the wait (finding 2).
2. **`PiecerPrompt` reads the stencil through `stencilstore.ReadForEngine`.**
   - Covered: there are two callers, `startPiecer` and `internal/shuttleparity/producers_test.go:388` (`buildPiecer`). Both pass a real engine, so neither hits `readInclude`'s refusal of an empty engine.
   - Covered: `TestStencils_EveryEngineBlockHasACopyPerEngine` holds, because `foreground-timeout` has a claude copy and a codex copy (`stencils.go:1275-1276`).
   - Covered: PATTERN-stencil-ownership says "a producer that fills a stencil … with no include map reads it through `stencilstore.ReadForEngine`", and the change now complies.
3. **The piecer stencil's new nudge item and foreground line.**
   - Covered: the earlier rules on reading the journal and nudging again only for something new are both kept (diff 001, lines 32-36).
   - Covered: the header comment names the engine block.
   - Not covered: the foreground line is unconditional, though the verb may be withheld (finding 3).
4. **`doc.go` piecer bullet.** Covered, and consistent with the code.
5. **`beam.piecer_timeout_min` now also sets the nudge wait.**
   - Not covered: the config comment at `internal/dobbyengine/template.yaml:23` and `docs/overview.md:2283` describe the setting only as the piecer's run bound (folded into finding 2).
6. **Commit message and departures.** No `Pattern-Departure:` trailer, and no declared PATTERN changes. The message's claims match the diff.

**Findings**

1. **BLOCKING · design** · `internal/dobbyengine/piecer.go:329-336`
   - The piecer's nudge verb blocks the agent for `timeout/2`, which is 5m0s at the default. That cap comes from `beam.piecer_timeout_min`, not from the keep-warm resolver for the piecer's role.
   - This breaks PATTERN-daemon-wakeups' rule: "Bounding a wait an agent blocks on: the cap from `shuttleengines`' one keep-warm resolver for the caller's role, never a constant bar its fallback" (`pattern/PATTERN-daemon-wakeups.md`, "Keep-warm cap").
   - On Claude the piecer role has no entry in `keep_warm_cap_roles`, so it gets `keep_warm_cap: 250s` with a `prompt_cache_ttl` of 5m (`internal/shuttleengine/claudeengine/template.yaml:3,8-9`). The 5m0s wait reaches the 5m cache lifetime, so the piecer's cache goes cold during every nudge. A larger `piecer_timeout_min` makes it worse.
   - No `Pattern-Departure:` trailer explains this.
   - Fix: cap the wait at `shuttleengines.KeepWarm(...).Cap` for the piecer strand, at most half the piecer's time. Alternatively, keep the wait within the cap and have the piecer re-run it.
2. **LOW · consistency** · `docs/overview.md:2279-2293` and `internal/dobbyengine/template.yaml:23`
   - The overview's piecer paragraph and the `piecer_timeout_min` config comment both describe the setting only as the piecer's run bound.
   - Neither says that the piecer's nudge now waits for the agent's reply, or that the wait is half of `beam.piecer_timeout_min`. Only the package doc (`doc.go:261-262`) was updated.
3. **LOW · consistency** · `contracts/stencils/beam/beam-template-piecer.md:47`
   - The line "Run `nudge` in the foreground … since it waits for the reply" renders whether or not the settlement table opened `nudge` to this piecer.
   - The verbs list is filtered by `piecerVerbsAt(level)`, and the item at lines 32-33 is conditional ("when it is among your verbs"). So a piecer without the verb is still told how to run it, which contradicts "Run only these verbs" (line 43).

**Tool calls**
- Grep for the old nudge wording in tests and docs, the overview's piecer passages, the `buildPiecer` parity test, and `piecer_test.go`'s creel and nudge lines. My context had none of these as call-site reads.
- `claudeengine/template.yaml` keep-warm and cache-TTL defaults, needed to compare the nudge wait with the piecer's keep-warm cap.

No throwaway repositories were created.
