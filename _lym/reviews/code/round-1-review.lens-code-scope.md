```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record's `## Goal`.

**Decisions** (the record is a decision record alone, with no `Added after Discussion` entries):
- G1: give the keep-warm cap a test seam that lets a test shorten it without opening the 60-second floor to configuration.
- G2: have plan review check a card's config values against the config's own limits.

**Per change:**
- C1, the linker-stamped floor seam in `internal/shuttleengine/claudeengine/command.go:211-252`: `KeepWarmFloorStamp`, `stampedKeepWarmFloor` and `keepWarmFloor`, with `checkKeepWarmCap` and the `ValidateKeepWarm` doc moved to the resolved floor. Traces to G1. Only the linker sets the floor; no config key, flag or environment value reaches it.
- C2, the smoke test in `internal/creelcli/smoke_broker_test.go:52-56` and `:143`: a stamped build through `lymbin.BuildWithLDFlags`, a 5-second `brokerKeepWarmCap`, and the new `brokerCallWindow`. Traces to G1. The board entry's "What happened" names `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` as the test the missing seam slowed, and this change uses the seam for it.
- C3, the package doc in `internal/shuttleengine/claudeengine/doc.go:346-348`, which states the 60-second floor and the stamp: forced by C1. The package doc already describes `claude.keep_warm_cap`.
- C4, the keep-warm section of `pattern/PATTERN-daemon-wakeups.md:216-219`, which states the floor, the stamp and that no config key, flag or environment value lowers it: forced by C1. It is the rule document for keep-warm caps, and the new paragraph records G1's own condition. No `Pattern-Departure:` trailer is needed, since it departs from no entry.
- C5, the new rubric bullet "A config value against its key's limits" in `contracts/stencils/loom/loom-rubric-plan-review.md:88-92`: traces to G2.

**Per decision:**
- G1 is built by C1 and C2, with C3 and C4 forced by C1.
- G2 is built by C5.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

Tool calls: none. My inherited context already held the decision record, the board entry, every piece of the diff and the commit log.
