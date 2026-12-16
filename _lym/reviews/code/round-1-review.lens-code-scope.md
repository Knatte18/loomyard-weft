```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a Goal point of the board entry.

**Decisions** (the record has only a Goal and no `Added after Discussion` entries):
- G1: with `shuttle.tenting` on, a hub restart (`lym beam stop --all`, then `lym beam start` in the prime) must bring the orch back up instead of refusing it. The fix is to start the orch unconfined, or to grant the prime's common git dir.
- G2: pin the fix with a test that restarts a tenting hub.

**Changes, each mapped to a decision:**
- C1: `Spec.OutsideTenter` and `specConfined`, and their use in `prepareLaunch`, `checkResume` and `relaunchForReprompt` (spec.go, tenter.go, crashresume.go, relaunch.go). Traces to G1, taking the unconfined option.
- C2: `RunState.OutsideTenter`, copied at spawn (rundir.go and the run.go literal). Traces to G1, so restarts and revivals that have only the record keep the orch outside tenter. The realignment of the run.go literal is gofmt output after a blank line was removed to stay at the file-length ratchet, which the summary states. It is forced by C2.
- C3: `TentingChanged` and `restartOnTentingChange` honour the record (tentingrestart.go). Traces to G1: a change of the switch must not restart the orch into tenter, where the prime refuses it.
- C4: revival honours the record (tenter.go `reviveRecordingTented` and `strandKeptOutsideTenter`). Traces to G1: a revived orch in the prime would otherwise hit the prime refusal.
- C5: `orchSpec` sets `OutsideTenter` (orchcli/start.go). Traces to G1. The removal of the blank line and the realignment in that field block are forced by the ratchet, as with C2.
- C6: docs edits (docs/overview.md, shuttleengine/doc.go, orchcli/doc.go). Forced by C1–C5, because the old sentences said every session, the orch's included, runs inside tenter.
- C7: test rows in tenterreach_test, tentingrestart_test, tenter_test and start_test. They trace partly to G2; the finding below covers the gap.

**Decisions, each with the changes that build it:**
- G1: built by C1–C5, with C6 forced.
- G2: partly built by C7 (see the finding).

Nothing in the diff is unrequested scope. Starting the orch unconfined in a beam as well as in the prime falls within G1's option of starting the orch unconfined "as the closed-area design runs it".

**Findings**

1. Severity MEDIUM, class `scope`, location `internal/orchcli/start_test.go:508` and `internal/shuttleengine/tenterreach_test.go:252`.
   - Summary: G2 asks for a test that restarts a tenting hub, and the diff adds none. No test stops and restarts a hub with tenting on and shows the orch coming up.
   - What exists: the orch's half is a field assertion on `orchSpec` (start_test.go:50–51 in the diff). The shuttle half is a `Runner.Start` row in the prime with `OutsideTenter` set (tenterreach_test.go:252, 280). No test joins the two through `lym beam start` or orchcli's start or resume path under tenting.
   - Severity: this is a regression guard for a behaviour that broke before, so it is MEDIUM at most under the rubric's test-economy rule.
   - Evidence: the decision record's Goal (decision-record.md:6), the diff piece 002 lines 48–51 and the diff piece 003 lines 252 and 280. The grep found no tenting test under internal/orchcli.
   - Fix: add one broad test (orchcli start or `beam start`, at the lowest tier that fits) that turns tenting on with a tenter seam present and starts the orch in a prime checkout. It should assert that the start goes on with no prime refusal and that the run record has `OutsideTenter` true and `Tented` false. Alternatively, extend an existing orchcli start test the same way.

Tool calls:
- One grep of internal/orchcli and internal/beam* tests for tenting coverage, to check whether any test restarts a tenting hub. My context lacked those test files.

Throwaway repositories created: none.
