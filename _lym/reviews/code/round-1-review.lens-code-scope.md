```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff's changes to the board entry's goal points.

**Per decision (goal points under `## Goal`, "What to do"; the record has no `Added after Discussion` entries):**
- G1 "Check septim: memory, the Go toolchain and the build cache": no change builds it. It is work on that machine, not a code change, and `_lym/landing/summary.md:32-33` says it is left to the machine's operator.
- G2 "Have the farm gate recognise a toolchain crash and either retry it, or report it as an infrastructure failure": built by C1. The retry goes through the existing no-verdict → `farmRerunCause` → `rerunAfterFarm` path (`internal/gatecli/farmroute.go:337-361`, `:395-396`). It runs on this machine, which the entry's "on another machine where one is available" allows. The infrastructure report is the line `markToolchainCrash` prints (`internal/gatecli/farmattempt.go:684-685`).
- G3 "Record which machine faulted, so repeated faults on one machine are visible": built by C2 and C3. C1 helps too, since its line names `answer.Machine` and the record's `Host` is set after the mark (`internal/gatecli/farmattempt.go:602`).

**Per change:**
- C1, detection and marking (`farmattempt.go`: `goFaultMarkers`, `toolchainFrames`, `toolchainCrash`, `markToolchainCrash`, the call site at `:597-600`, and the `runFarmAttempt` doc at `:417-418`) → G2. It also matches linker and assembler frames, SIGBUS and "unexpected signal during runtime execution". These are other forms of the same toolchain crash the entry names, so they are not extra scope.
- C2, `RunRecord.ToolchainCrash` plus the `Outcome` doc line (`internal/gateslot/runlog.go:99`, `:140-142`) → G3.
- C3, `toolchainCrashes` in the report row (`internal/gatecli/report.go`) → G3 ("repeated faults on one machine are visible").
- C4, doc text in `internal/gatecli/doc.go`, `internal/gatecli/farmdoc.go` and `internal/gateslot/doc.go` → forced by C1–C3, which make that text stale.
- C5, `TestToolchainCrash`, `TestMarkToolchainCrashNamesTheMachineAndJudgesNoCode` and the `TestGateReport` row/struct change → forced by C1 and C3.
- No change traces to nothing, and no commit in range carries a `Pattern-Departure:` trailer, so none needs one.

**Findings:**
1. Severity LOW, class `decision`. Location: `_lym/landing/summary.md:32`, the diff as a whole for goal point G1.
   - Summary: the goal point "Check septim: memory, the Go toolchain and the build cache" has no change building it, and no diff can build it.
   - Fix: defer it to the run's parent, who rules it out of scope for the diff or files it as an operator task or board note. The code needs no change.
   - Evidence: `_lym/discussion/decision-record.md:48`; `_lym/landing/summary.md:32-33`.

No other scope findings. G2 and G3 are each fully built, and every change traces to a goal point or is forced by one.

Tool calls: none. I created no throwaway repository.
