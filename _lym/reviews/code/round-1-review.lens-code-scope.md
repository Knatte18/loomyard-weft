```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to a goal point of the decision record.

**Decisions.** The record's `## Goal` has four points and no `Added after Discussion` entries.
- **G1.** A parked goto whose plan-ahead record does not decode gets its own way forward, naming the record's path and how to repair it. The corrupt-record row of `TestParkedGoto_OverRealHub` asserts that way forward.
- **G2a.** A parked run holds no slot under `beam.hub_max_runs`, as it holds none under `beam.max_runs`.
- **G2b.** A resume of a parked run takes a slot under both caps and waits when either is full.
- **G3.** `lym tender resume` on a paused parked run lifts the pause and leaves the run parked.

**Each change and the goal point it traces to**
- **C1.** `internal/loomcli/gotoresume.go` `clearParkMarkAfterGoto`, the `state.ErrDecode` branch with a way forward naming the path, its removal and commit, and a goto to Ahead-Check → G1. The goal lets the diff either name the repair or remove the record; it names the removal as the repair, which the goal allows.
- **C2.** `internal/loomcli/aheadawait_integration_test.go`, the corrupt-record row's new name and new `wantErr` lines → G1, since the goal asks for this row's change by name. The test's doc comment is forced by C1.
- **C3.** `internal/battencli/dobbyreads.go`: `HubSlots` with its new `parkedHoldsNoSlot` judgment, the new `parkedHoldsNoSlot` helper, and the updated doc comment → G2a.
- **C4.** `internal/dobbyengine/parked.go`, the exported `ParkedHoldsNoSlot` → G2a. It is the slot rule C3 calls, so C3 forces it.
- **C5.** `internal/battencli/hubslots_integration_test.go`, three parked rows and their arrangement → G2a, as the tests of C3.
- **C6.** `internal/dobbyengine/parked.go` `resumeParkedRuns`, which reads the hub and checks `hubCapHolds`, plus its doc comment → G2b.
- **C7.** `internal/dobbyengine/doc.go`, two hunks covering the hub-count rule and the resume under both caps → forced by C3, C4 and C6, which make the package doc stale.
- **C8.** `internal/dobbyengine/parked_test.go`, the new hub-cap subtest → G2b, as the test of C6.
- **C9.** `internal/tendercli/runintents.go`: the new `resumeVerdict` and its call from the `Verdict` seam → G3.
- **C10.** `internal/tendercli/cli.go` help text and `internal/tendercli/doc.go` → forced by C9, since they document what `resume <slug>` does with a parked run.
- **C11.** `internal/tendercli/runintents_test.go`: the new `TestResumeVerdict`, the file header change and its imports → G3, as the test of C9.

**Each goal point and the changes that build it**
- G1: C1, C2.
- G2a: C3, C4, C5.
- G2b: C6, C8.
- G3: C9, C11.

Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

**Findings:** none.

I made no tool calls and created no throwaway repositories.
