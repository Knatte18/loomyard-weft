```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: trace each change in the diff to a goal point of the board entry, which is the whole answer key here (a decision record with no plan).

**Decisions** (the board entry under `## Goal` in `_lym/discussion/decision-record.md:3-15`; the record has no `Added after Discussion` entries):
- G1: the parent's `circling accept` or `continue` overrides the arbiter's hold and ends the arbiter's attempt.
- G2: the alternative remedy, where the arbiter first checks whether its findings are already settled on the branch and hands on at once. The entry says "either of", so building G1 satisfies the entry and G2 needs no change of its own.

**Changes, each mapped to a decision:**
- C1, admitting the parent over a live hold (`internal/loomcli/circling.go`: `settlerRefusal` returns `hold` and `overrides`, the parent's call no longer meets the hold refusal, and `circlingWayArbiterHolds` is removed): G1.
- C2, ending the attempt after the record (`circlingVerb`'s `overrides` block, `circlingWayArbiterUnended`, the `endArbiterAttempt` dependency and its `preRun` wiring, the `arbiter_attempt_ended` envelope key, the hub-event text): G1.
- C3, extracting `pairShuttleRunner` from `stepStopRunner` (`internal/loomcli/looparm.go`): forced by C2, because the circling `preRun` needs a runner to stop the strand.
- C4, the overridden mark (`internal/loomengine/arbiter.go`: `MarkArbiterOverridden`, `ArbiterOverridden`, the `arbiterMarkPresent` refactor of `ArbiterApplied`, the file-header line): G1. The mark is how the parent's call ends the attempt.
- C5, ending an overridden attempt as a hand-on (`internal/shedarbiter/call.go`: the overridden checks in `conclude` and `handOnWith`, the in-process check in `settleFresh` after the start, the `overriddenReason` and `overriddenQuestion` constants; `internal/sheddriver/agentshuttle.go` `CauseOverridden`): G1. These make the stopped attempt hand the stop on at once and keep it from withdrawing the parent's decision.
- C6, doc comments and help text (`circling.go` file header, `circlingVerb` doc, `settlerRefusal` doc, long help; `internal/loomcli/doc.go`; `internal/shedarbiter/doc.go` "An overridden attempt"): forced by C1, C2 and C5, which made the old "one settler" prose stale.
- C7, tests (`circling_test.go` Records rows, the Refusals row and the `wantRecords` field; two `call_test.go` Rerun rows): forced by C1, C2 and C5.

**Decisions, each mapped to the changes that build it:**
- G1: C1, C2, C4 and C5, with C3, C6 and C7 forced by them. Built.
- G2: no change, and none is needed because G1 already satisfies the "either of" proposal.

**Findings:** none. Every change traces to G1 or is forced by a change that does, and the entry asks for no change the diff leaves unmade. The commit carries no `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. Throwaway repositories created: none.
