```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

**Decisions.** The decision record is the only answer key. It has no `Added after Discussion` entries. Its board entry's `## What to do` holds two goal points:
- **G1:** "Record the step in flight each time the loop advances, so `loop-exited` names the step that was running (or say that the named step is the one the loop call started at)."
- **G2:** "Check whether the `session state disagrees` warning is expected for a weaver interrupted this way."

**Per change:**
- **C1** (`internal/shedverbs/loopwait.go:744-758`, `deadLoopStop`'s detail logic): traces to G1. When the status file has moved to another producer, the detail names the status file's step as in flight and names the step the child started at. The diff gets there by reading the status file, not by recording the step each time the loop advances. The goal's wording ("so `loop-exited` names the step that was running", plus its own fallback) admits that route, and `_lym/landing/summary.md` explains the choice under Design decisions.
- **C2** (`internal/shedverbs/loopwait.go:721-732`, `deadLoopStop` doc comment): forced by C1.
- **C3** (`internal/shedverbs/loopwait_test.go:718`, the expected string of the `StatusMovedByTheChild_StepFilesStillNamed` row): forced by C1.

**Per decision:**
- **G1:** built by C1, with C2 and C3 forced by it. Finding F1 below covers what it leaves out.
- **G2:** no change in the diff. The ask is a check, and its conclusion needs no code change. `_lym/landing/summary.md` (Design decisions, second bullet) records the result: the warning is expected, since the session state runs in shadow mode with `stands=loop`. That matches `internal/shuttleengine/waitshadow.go:1-2` (the loop never branches on the session state) and `:213`. Answered; no finding. The commit message does not mention it, and the goal does not require that.

**Unrequested scope:** none. Every hunk traces to G1 or is forced by C1, and the range has no `Pattern-Departure:` trailer.

**Findings**

- **F1**
  - severity: LOW
  - class: scope
  - location: `internal/shedverbs/loopwait.go:747`
  - summary: G1 is met only when the status file's producer differs from the pid record's.
    - When the child's own row bounces back to the producer it started at, the status file still reads that producer, but the history has grown. `inFlightAt` (`loopwait.go:691`) also compares history length; `moved` here does not.
    - In that case the detail still says "step A was in flight", for a row the history records as finished. It neither names the running step nor says that A is the step the child started at, which was the goal's fallback.
    - Test row `StatusMovedInHistoryOnly_NoNowReadsClause` (`internal/shedverbs/loopwait_test.go:723-728`) pins this wording.
  - evidence: `internal/shedverbs/loopwait.go:691`, `:747-758`; `internal/shedverbs/loopwait_test.go:723-728`; decision record `## What to do`.
  - fix: when the history has grown but the producer has not changed, still state that the named step is the one the child started at.

I made no tool calls and created no throwaway repositories.
