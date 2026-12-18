```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced the diff's changes to the decisions in the decision record alone, with no plan.

Decisions:
- G1, the goal under `## Goal` in "What to do": find the source of the intermittent failure in `TestStartCapture/an_unreadable_wait_record_keeps_a_queued_child_queued` and make the test deterministic.
- A1, the Added after Discussion entry (parent, 2026-12-18): move the wait-record changes from a goroutine into the synchronous read callback, with production code unchanged.

Changes. The only hunk is at `internal/driftengine/spawn_test.go:301-341`, and its parts group into one purpose:
- C1: in the subtest's spawn seam, `waitPath` and `badPath` are now plain variables, and the goroutine and its `corrupt`/`left` channels are removed (lines 304-310).
  This traces to A1 and G1.
- C2: the read callback now writes the bad record on the second queued read and removes both records and writes running on the second failed read (lines 315-340).
  This traces to A1 and G1.
- C3: the `atomic.Int32` counters became plain `int` (line 305).
  This change is forced by C2: the counters are now touched only from the goroutine that runs StartCapture, so they need no atomics.
- C4: a comment explaining the determinism (lines 312-314).
  This traces to C2 and A1.

Per decision:
- G1 is built by C1 to C4: the source is named in the commit's `Root-Cause:` trailer and the fix is in the test.
- A1 is built by C1 and C2. `git diff --stat` shows only `internal/driftengine/spawn_test.go` changed, so production code is unchanged as A1 states.

Findings: none. Every change traces to G1 or A1, and both decisions are built.

Tool calls: none.
