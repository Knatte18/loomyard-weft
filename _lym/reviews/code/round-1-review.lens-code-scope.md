```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the goal points of the decision record.

**Decisions** (decision record alone: the goal points under `## Goal`; the record has no `Added after Discussion` entries):
- G1: find why the derived state reads halted around a Code-Bouncer step while batten and the child run.
- G2: make the run watch post a stop only for a run that stopped.

**Per change:**
- C1, `internal/battencli/dobbyreads.go:375-383`: the child status mtime is now read before `listing.Read` and `runfsm.Judge`, and the later read is removed. Traces to G1 and G2. The commit's `Root-Cause:` trailer names the cause G1 asks to find: the mtime was read after the state was derived. This change removes it.
- C2, `internal/dobbyengine/runwatch.go:309-323`: `watchStop` takes a derived `Halted` as a stop only when `!reading.ChildRead`. Traces to G2.
- C3, `internal/dobbyengine/doc.go:519-522`, plus the field doc at `internal/dobbyengine/passes.go:52-53`. Forced by C2 (the run watch's stop rule in the package doc) and C1 (the read order of `ChildStatusModified`).
- C4, `internal/dobbyengine/runwatch_test.go:303-319`: rows `AHaltedStateOverAChildThatResumedIsNoStop` and `AHaltedStateWithNoChildStatusIsAStop`. Forced by C2: the first pins the new no-stop case, the second the kept stop with no child status.

**Per decision:**
- G1: built by C1. The cause is recorded in the commit message's `Root-Cause:` trailer and in `_lym/landing/summary.md` `## Cause`.
- G2: built by C2, with C1 closing the window that produced the mismatched pairing.

**Findings:** none. Every hunk traces to G1 or G2 or is forced by a change that does, and no goal point is left unbuilt. The diff touches no other behaviour. `triggerFor` reads the same field and only sees an earlier read time; that sits with the affected-set lens.

I created no throwaway repositories and made no tool calls.
