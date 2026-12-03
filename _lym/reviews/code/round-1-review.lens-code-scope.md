```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the decision record's goal and its added entry.

**Decisions**
- G1 (board entry `## Goal`, Idea): find the timing `TestRun_Send_ConcurrentSendsTypeInSequence/a_send_beside_a_gated_re-prompt` depends on and make it deterministic.
- A1 (Added after Discussion, parent, "No bug fixed: the flake is the test's own race"):
  - only `internal/shuttleengine/run_test.go` changes;
  - the notice Send starts from inside the re-prompt's typing;
  - the writer's second turn end is appended after the notice Send returns;
  - no production code changes.

**Changes → decision**
- C1, the `paneReed.onFirstKey` and `firstKey` fields, the hook in `SendKey`, and its doc line (run_test.go diff hunk 1): traces to G1 and A1 ("starts from inside the re-prompt's typing").
- C2, the `gatedRunWithNotice` rewrite (diff hunks 2–3):
  - `noticeStarted` and `noticeSent` channels and `afterNotice`;
  - the step calls `afterNotice` before appending `STOP:turn2`;
  - the notice goroutine starts from `onFirstKey`;
  - `noticeErr` gets a default "never sent" error;
  - the helper's doc comment is updated.

  Traces to G1 and A1 (both sync points). The default `noticeErr` and the non-blocking `afterNotice` are forced by C1/C2: with no `WaitGroup` and a lazily started goroutine, the helper needs a defined result when the hook never fires.
- C3, the test doc comment and the order assertion (diff hunk 4): forced by C1/C2. The order is now deterministic, so the "either position" check tightens to "re-prompt first, notice second", and the doc states what the subtest now checks. Traces to G1.

**Decision → changes**
- G1: C1, C2, C3.
- A1: C1 and C2. "Only run_test.go" holds: the diff touches no other file (diff piece `001-internal-shuttleengine.diff` holds only `internal/shuttleengine/run_test.go`). "No production code changes" holds.

**Findings:** none. Every change traces to G1 or A1, or is forced by one that does, and every decision has a change that builds it.

Tool calls: none. No throwaway repositories created.
