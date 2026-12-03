```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points of the decision record, which has no `Added after Discussion` entries.

**Decisions (the board entry under `## Goal`; the record has no added entries)**
- G1: An arbiter's own `lym loom circling accept` or `continue` is refused with "no arbiter attempt holds the stop" within its deadline. The entry says the cause is not traced; it is a bug labelled `bug`, `arbiter`, `loom`. Fixing it means tracing the cause and making the arbiter's verbs pass while it judges.
  - Changes that build it: C1, with C2 to C7 forced by C1.

**Per change**
- C1: the marker, with the attempt and its deadline, is written before `Shuttle.Start` (`internal/shedarbiter/call.go:325-329`). Traces to G1: the `Root-Cause:` trailer of 160b9f6e0 names the late marker write.
- C2: a failed start removes the marker (`call.go:333`). Forced by C1. Without it, a failed start leaves a marker holding the stop until the deadline with no agent.
- C3: a failed record after a successful strand stop removes the marker (`call.go:342`). Forced by C1. Before, a failed attempt-record write left no marker, because the marker was written inside `recordStartedArbiter`; now the pre-start marker stands.
- C4: `settleExisting` treats a marker with no strand as not owned (`call.go:166-168`). Forced by C1, which adds the strandless marker state that `settleExisting` would otherwise read as owned with an empty GUID.
- C5: comment updates at `call.go:337-338` and `call.go:349`. Forced by C1 and C3.
- C6: the marker lifetime paragraph in `internal/shedarbiter/doc.go:18-20`. Forced by C1 and C2.
- C7: test changes. Forced by C1.
  - The fake's `onStart` hook and the marker-at-start assertion in `TestCall_SpawnPath`, at `call_test.go:580` and `call_test.go:658-660`, pin C1.
  - `TestCall_StartFailureReleasesTheHold` pins C2.
  - The rewritten unwritable-marker case at `call_test.go:1352-1361` is forced because C1 moved the first marker write before the start: the old setup would fail the pre-start write and never reach the stop path that case names.

**Findings:** none. Every change traces to G1 or is forced by a traced change, and G1 is built. No change touches the report `docs/research/stop-classes-remeasure.md` or any other unlicensed site.

Tool calls: none. Everything the lens needed was already in the inherited context. No throwaway repositories were created.
